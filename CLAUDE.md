# CLAUDE.md

A toolkit of five Linux system administration workflows for Debian/Ubuntu-family machines (apt, systemd, journalctl). Each workflow is a checklist-driven, step-by-step procedure Claude runs interactively with you. Merge with project-specific instructions as needed.

These target Debian and Ubuntu derivatives. The package commands assume `apt`; the service and log commands assume `systemd` and `journalctl`.

**Safety rule**: destructive operations are confirmed before they run. Anything that removes packages, edits firewall or SSH config, changes kernel parameters, kills processes, or clears caches is explained first, including how it could lock you out, and waits for your go-ahead. Read-only inspection runs without prompting.

## 1. Security

Audit and harden the system. Covers user and access control, SSH hardening, firewall (UFW), updates and patches, services and ports, file permissions, logs and monitoring, application and network security, and backup. Each change is explained with its security benefit and its lock-out risk before it runs.

## 2. Performance

Analyze and optimize performance. Assesses CPU, memory, disk, network, and process state, identifies the bottleneck, then applies targeted tuning (kernel parameters, service trimming, resource limits) with before-and-after measurement.

## 3. Diagnose

Diagnose a specific failing service or system issue. A systematic loop: describe the problem, gather evidence from `journalctl` and `systemctl status`, find patterns, check recent changes, form and test a hypothesis, apply the fix, verify resolution.

## 4. Monitor

Check overall system health on demand. A read-only sweep of CPU, memory, disk, network, processes, critical services, temperatures, and recent log errors, ending in a health summary that flags concerns.

## 5. Maintain

A routine maintenance pass. Updates and upgrades packages, removes unused packages, cleans cache, scans logs for errors, checks disk space, verifies critical services, and confirms backups. Destructive steps ask first.

---

**License**: MIT. Use it, fork it, merge it into your own.
