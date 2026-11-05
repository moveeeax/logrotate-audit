# logrotate-audit

> Find the rotation rule that has quietly matched zero files for two years.

**Status:** 🚧 In development

## Overview

Verify that logrotate configurations actually match existing log files and that rotation preserves ownership and mode, catching rules that silently apply to nothing.

## Features

- Expands every glob in `logrotate.conf` and `logrotate.d` and lists the rules that match no file at all
- Lists log files that no rule covers, which is usually where the disk went
- Checks `create` and `su` directives against each file's current owner, group and mode
- Detects overlapping rules where two configs claim the same path with conflicting retention
- Flags rotation without a `postrotate` reload for files still held open by a running process
- Estimates retained bytes per rule, so `rotate 52 daily` on a 4 GB log is visible before the partition fills

## Stack

Go + cobra, prometheus/procfs for open-file checks, golang.org/x/sys/unix for stat.

## Usage

```bash
logrotate-audit --config /etc/logrotate.conf --logdir /var/log --format table --fail-on unmatched
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [opsbox](https://github.com/moveeeax/opsbox/issues/5).
