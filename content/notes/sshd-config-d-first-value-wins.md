---
title: "sshd_config.d drop-in ignored: sshd keeps the first value, so 99-hardening.conf loses to 50-*.conf"
summary: "sshd uses the first value it reads for each keyword, and `sshd_config.d/*.conf` loads in lexical order, so `99-hardening.conf` loses to an earlier vendor file such as Fedora's `50-redhat.conf` (`X11Forwarding yes`) or Ubuntu's `50-cloud-init.conf`. Name the drop-in `10-*.conf` and check with `sshd -T`."
date: 2026-12-09
status: working
verified_at: 2026-12-09
verified_how: "Reproduced with a throwaway config and `sshd -T -f` on Fedora 45 (OpenSSH 10.6p1): 50-vendor.conf `X11Forwarding yes` + 99-hardening.conf `X11Forwarding no` gave `yes`; renaming the drop-in to 10-hardening.conf gave `no`. Fedora 45's 50-redhat.conf read on the same host. The fix has run on a Fedora 45 workstation since 2026-11-19."
applies_to:
  OpenSSH: "any version with Include (7.3+); reproduced on 10.6p1"
  OS: "Fedora (50-redhat.conf), Ubuntu / Debian cloud images (50-cloud-init.conf), any distro whose sshd_config starts with Include"
keywords:
  - "sshd_config.d not working"
  - "sshd_config.d override not applied"
  - "99-hardening.conf ignored"
  - "50-redhat.conf X11Forwarding yes"
  - "50-cloud-init.conf PasswordAuthentication yes"
  - "sshd -T"
---

## Symptom

You put hardening settings in `/etc/ssh/sshd_config.d/99-hardening.conf`, the last file in the directory, expecting it to win. `sshd -T` shows some of them unchanged:

```
$ cat /etc/ssh/sshd_config.d/99-hardening.conf
X11Forwarding no
$ sudo sshd -T | grep -i '^x11forwarding'
x11forwarding yes
```

(OpenSSH 10 prints the keyword as `X11Forwarding`.)

## Cause

`sshd_config(5)`: "For each keyword, the first obtained value will be used." Most distributions put `Include /etc/ssh/sshd_config.d/*.conf` at the top of `/etc/ssh/sshd_config`, and the glob is expanded in lexical order. A vendor drop-in that sorts earlier sets the keyword first, and your later file is ignored for that keyword.

Common culprits:

| Distribution | Vendor drop-in | Sets |
|---|---|---|
| Fedora / RHEL family | `50-redhat.conf` | `X11Forwarding yes` (plus `UsePAM yes`, GSSAPI options) |
| Ubuntu / Debian cloud images | `50-cloud-init.conf` | `PasswordAuthentication`, written by cloud-init from `ssh_pwauth` (`yes` on some images and providers) |

This is the reverse of how most `*.d` directories behave (systemd units, sysctl.d: the last file wins), which is why `99-` looks right.

## Fix

Name the drop-in so it sorts before the vendor files:

```bash
sudo mv /etc/ssh/sshd_config.d/99-hardening.conf /etc/ssh/sshd_config.d/10-hardening.conf
sudo sshd -t && sudo systemctl reload sshd   # the unit is `ssh` on Debian/Ubuntu
```

Don't edit the vendor file: package updates and cloud-init may rewrite it.

## Verify

Print the effective configuration and check every keyword you care about:

```bash
sudo sshd -T | grep -Ei '^(x11forwarding|passwordauthentication|permitrootlogin|kbdinteractiveauthentication) '
```

To see the rule without touching the running server, build a throwaway config:

```bash
mkdir -p /tmp/sshdtest/d && cd /tmp/sshdtest
ssh-keygen -q -t ed25519 -N '' -f hk
printf 'Include %s/d/*.conf\n' "$PWD" > cfg
echo 'X11Forwarding yes' > d/50-vendor.conf
echo 'X11Forwarding no'  > d/99-hardening.conf
/usr/sbin/sshd -T -f cfg -h "$PWD/hk" | grep -i '^x11forwarding'   # yes
mv d/99-hardening.conf d/10-hardening.conf
/usr/sbin/sshd -T -f cfg -h "$PWD/hk" | grep -i '^x11forwarding'   # no
```

## Not working

- If `sshd -T` already shows your value, the drop-in is fine; check `Match` blocks, which `sshd -T` does not apply unless you pass `-C user=...,host=...,addr=...`.
- Settings placed in the main `sshd_config` *after* the `Include` line lose to every drop-in for the same reason.
