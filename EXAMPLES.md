# Examples

One short worked example per skill. Each shows the workflow applied to a realistic situation on a Debian/Ubuntu-family machine.

---

## 1. Security: a quick access check

**Scenario**: A small VPS has been running for a while and you want to confirm nothing obvious is exposed.

The workflow starts read-only. It reviews accounts, sudo, and SSH exposure:

```bash
getent passwd | awk -F: '$3 >= 1000 && $3 < 65000 {print $1}'
sudo -l -U "$USER"
sudo ss -tlnp
```

The first command lists human user accounts, the second shows your sudo grants, the third lists every listening port and the process behind it. Suppose `ss` shows `sshd` listening on `0.0.0.0:22` with password authentication still enabled. The workflow names the risk before changing anything:

> Password auth on a public SSH port invites brute force. The fix is to set `PasswordAuthentication no` in `/etc/ssh/sshd_config` and reload sshd, but only after confirming your key is in `~/.ssh/authorized_keys`, or this locks you out.

You confirm your key is present, approve, and it applies the change and reloads `sshd`. UFW is then set to default-deny with port 22 allowed. Nothing destructive ran without a confirm.

---

## 2. Performance: a slow application server

**Scenario**: A box feels sluggish under load and you do not know why.

The workflow assesses each subsystem before forming an opinion:

```bash
top -bn1 | head -20
free -h
df -h
iostat -x 1 5
```

CPU sits at 30 percent and memory has headroom, so those are ruled out. `iostat` shows `%iowait` near 40 and one disk at 95 percent utilization. The bottleneck is disk I/O, not CPU or RAM. The workflow then narrows in:

```bash
sudo iotop -bon1 | head -15
```

A backup job is reading the entire data directory during peak hours. The recommendation is to reschedule it off-peak via cron and, separately, to check whether the disk is failing with `smartctl`. Because the diagnosis came from measurement, the fix targets the actual constraint instead of adding RAM that would not have helped.

---

## 3. Diagnose: a service that will not start

**Scenario**: `nginx` failed to come up after a config edit.

The loop opens by gathering evidence rather than guessing:

```bash
systemctl status nginx --no-pager
journalctl -u nginx -xe --no-pager | tail -30
```

The journal shows `bind() to 0.0.0.0:80 failed (98: Address already in use)`. Hypothesis: another process already holds port 80. Test it:

```bash
sudo ss -tlnp | grep ':80'
```

An old `apache2` instance is still bound to 80. Root cause confirmed: it is not an nginx config error at all. The fix is to stop and disable `apache2`, then start `nginx`:

```bash
sudo systemctl disable --now apache2
sudo systemctl start nginx
systemctl is-active nginx
```

The final `is-active` verifies resolution. The workflow notes the lesson: `Address already in use` points at a port conflict, not the service whose start failed.

---

## 4. Monitor: a routine health sweep

**Scenario**: You want a single read-only snapshot of a machine before leaving it unattended.

The sweep touches each area and produces a summary:

```bash
uptime
free -h
df -h
systemctl --failed --no-pager
journalctl -p 3 -b --no-pager | tail -20
```

Load is normal and memory is fine. `df -h` shows `/` at 88 percent, a flag but not yet critical. `systemctl --failed` lists one failed unit, `logrotate.service`, and the priority-3 journal entries explain it ran out of space mid-rotation, which ties back to the 88 percent disk. The summary reports: disk filling on `/`, one failed unit downstream of it, everything else healthy. No changes are made; monitoring is observation only. The natural next step is a maintenance pass.

---

## 5. Maintain: a routine maintenance pass

**Scenario**: Regular upkeep on a machine that has not been touched in a while.

The pass runs in order, asking before anything destructive:

```bash
sudo apt update
apt list --upgradable
```

It shows the upgradable list and asks before applying. You approve:

```bash
sudo apt upgrade
sudo apt autoremove
```

`autoremove` lists the orphaned packages it intends to remove and waits for confirmation before doing so. The pass then checks the journal for errors, disk space, and critical services:

```bash
journalctl -p 3 -b --no-pager | tail -20
df -h
systemctl is-active ssh cron
```

Finally it confirms the backup job has a recent successful run before reporting done. The disk freed by `autoremove` and the cache clean is reported as a before-and-after figure. Every removal in this pass was confirmed first.
