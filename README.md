# BrowserBox on multiple Ubuntu hosts with Ansible

**Deploying with Ansible and need a key?** [**Get your product key**](https://browserbox.io/go/gh-recipe-ansible-readme-key?to=evaluate). The playbook stops without a valid key. Commercial is $149/seat/year. To try it first: $29/seat for 7 days with any email (refunded when you buy), or $5 for 14 days with a company domain.

**Draft:** a licensed single-host test completed deployment and teardown, but exposed unexpected UFW allow rules. A temporary single-origin tunnel returned HTTP 200 from the main endpoint; the four-origin proxy, a browser session, and multi-host operation remain untested. Keep an independent provider firewall in place.

See the [on-premise remote browser isolation guide](https://browserbox.io/guides/on-premise-remote-browser-isolation).

The playbook installs one BrowserBox instance per Ubuntu 24.04 host using the [public installer](https://browserbox.io/install.sh). You provide an existing TLS reverse proxy or Cloudflare Tunnel and a hostname for each host. This is a multi-host recipe, not `bbx fleet` seat-pool orchestration.

## Before you run

- Ansible Core on the control machine; SSH access and passwordless sudo on each fresh Ubuntu 24.04 target. Review the [BrowserBox terms](https://github.com/BrowserBox/BrowserBox/blob/main/LICENSE.md) before installing. The installer email records agreement to the terms.
- Set up DNS, TLS and your proxy or tunnel yourself. The [proxy guide](https://docs.browserbox.io/setup/) requires separate origins for the audio, document, main and DevTools services. For the default port, configure `p8886`, `p8887`, `p8888` and `p8889` subdomains of each host's `bbx_hostname`, route each to the corresponding HTTP port, and support WebSocket upgrades. Open the main `p8888` origin. A single-origin proxy does not carry all services correctly. Provision distinct hostnames and routes for each host; this recipe does not configure or verify the edge.
- Allow outbound HTTPS for the installer, updates and the four licence endpoints in the [network requirements](https://docs.browserbox.io/installation/). The full installer installs packages and may upgrade the OS. Use dedicated hosts.
- UFW is enabled with a deny-incoming policy. SSH port 22 is allowed only from `bbx_ssh_cidr`; set it to the address or network you actually use. If your proxy runs on the same host, leave `bbx_proxy_cidr` empty: loopback traffic does not need a UFW rule. For a remote proxy, set its private source CIDR; the playbook adds allow rules for TCP 8886-8889 from that CIDR. The proxy-to-host HTTP connection needs a trusted private network. Review UFW rules before and after running: the playbook preserves them and does not remove broad rules or old CIDRs. In our licensed test, installation and startup added public TCP 80, 443 and 8886-8890 allow rules on IPv4 and IPv6, despite the deny-incoming default. Those rules remained after teardown. Configure equivalent IPv6 restrictions and keep an independent upstream firewall in place.
- The live installer restores an active UFW after a full install, but v21.0.3 `bbx stop` can still disable it. The playbooks restore UFW in an `always` block; this does not prevent a temporary gap or recovery after a host/control connection failure. Protect the host with an independent upstream firewall and verify `sudo ufw status` after install and teardown. See the [firewall warning](https://docs.browserbox.io/installation/).
- The `bbx` service account has passwordless root sudo for the installer and BrowserBox operations. Restrict access to this account and use dedicated machines.

## Configure and deploy

Copy the example and replace every hostname, address, email and management CIDR. Add as many hosts as needed. Verify SSH host keys using your provider's trusted channel.

```sh
cp inventory.example.yml inventory.yml
$EDITOR inventory.yml
export BBX_LICENSE_KEY
ansible-playbook -i inventory.yml deploy.yml
```

Set `BBX_LICENSE_KEY` securely in your shell before the playbook. Alternatively create an Ansible Vault file containing `bbx_license_key`, then run `ansible-playbook -i inventory.yml -e @vault.yml --ask-vault-pass deploy.yml`. Never commit the inventory if it contains sensitive network information, the vault password, or the key. The playbook suppresses sensitive Ansible output; the documented `bbx certify` interface passes the key as a process argument on the target, so restrict access to that host and its process list.

The playbook stores installation and configuration markers on each host and avoids repeating those steps on a normal rerun. Run the same command a second time to check idempotence. These markers do not implement upgrades or licence rotation; see below before changing them. A failed task stops the affected host and Ansible reports a nonzero exit status.

## Verify and remove

The first run without a key deliberately fails at `Require a licence before activation` on each host, with `Supply BBX_LICENSE_KEY or an encrypted vault variable before activation.` This is a nonzero exit, not a successful deployment. With a key, a successful run should end in `PLAY RECAP` with `failed=0` for every host; repeat it and check `changed=0`. On one licensed test host, deployment reported `failed=0`, and a rerun reported `changed=0` and `failed=0`.

After a licensed run, check each host privately:

```sh
ssh ubuntu@HOST 'sudo ufw status verbose; sudo -H -u bbx bbx status --json'
```

UFW should report `Status: active` and `deny (incoming)`; BrowserBox status should report `"running":true`. Obtain the login link from the BrowserBox account and keep it private: it contains a reusable bearer token. Route it through the main `p8888` facade and test the login, browser, audio and DevTools from a client outside the host. A local listening port does not prove the edge routes work.

The markers in `/var/lib/bbx-ansible-fleet` deliberately prevent an automatic re-setup, which would rotate the login token. Changing hostname or port fails until the operator explicitly reconfigures. For this draft, tear down and redeploy to change those values; back up any data you need first. To replace a licence, follow the [licensing guide](https://docs.browserbox.io/licensing/) and manage the certification marker deliberately. The recipe does not install a boot-time service or manage upgrades; rerun the playbook after a reboot and manage updates separately.

Teardown is destructive: BrowserBox's uninstall removes its config and website data, and this recipe removes the dedicated `bbx` account and home. It is intended for dedicated hosts only.

```sh
ansible-playbook -i inventory.yml teardown.yml
```

A successful teardown ends with `failed=0` for each host. The tested unlicensed path removed `/usr/local/bin/bbx`, the recipe markers, the account and its sudo grant, and left UFW active. The licensed running-instance stop and uninstall completed on one host. Existing firewall rules, packages, installer-created system groups and other machine changes are retained; review them or destroy the dedicated hosts. UFW may be disabled briefly by the affected BrowserBox version, so check it immediately and keep an independent firewall in place.

## Test status

On 2026-12-04, a fresh disposable Ubuntu 24.04 host completed the licensed playbook, reported BrowserBox running and listened on port 8888. A rerun reported `changed=0`; teardown reported `failed=0` and removed the CLI. A temporary single-origin tunnel to the main service returned HTTP 200 from outside the host. This did not test login, a browser session, audio, DevTools, the documented four-origin proxy, or multiple hosts. UFW was active with default deny, but public allow rules for TCP 80, 443 and 8886-8890 were present after startup and remained after teardown. An independent provider firewall allowed SSH from the management IP only; a direct outside connection to port 8888 timed out. The playbook does not remove the broad UFW rules.

Recipe files are MIT licensed. BrowserBox itself is proprietary software under its own licence.
