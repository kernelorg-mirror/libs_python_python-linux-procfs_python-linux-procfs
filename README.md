# python-linux-procfs

Python abstractions for the Linux kernel `/proc` filesystem.

`python-linux-procfs` turns `/proc`'s raw text files into Python
dicts and objects, so tools can read process statistics, CPU
topology, interrupt counts, etc. without hand-parsing kernel
file formats.

Original Author: Arnaldo Carvalho de Melo <acme@redhat.com>

Maintainer: John Kacur <jkacur@redhat.com>

License: GPL-2.0-only.

## Sending Patches

Send patches to the Maintainer and
cc linux-rt-users <linux-rt-users@vger.kernel.org>

## Installation

```bash
pip install .
```

Requires Python 3.9 or later.

## Testing

```bash
python3 bitmasklist_test.py
```

## Usage example: list first five processes

`procfs.pidstats()` scans `/proc` and builds a dict of every running
process.

```python
from procfs import procfs

ps = procfs.pidstats()
print(f"{len(ps.keys())} processes running")
for pid in list(ps.keys())[:5]:
    p = ps[pid]
    print(f"  {pid}: {p['stat']['comm']}")
```

Example output:

```
573 processes running
  1: systemd
  2: kthreadd
  3: pool_workqueue_release
  4: kworker/R-rcu_gp
  5: kworker/R-sync_wq
```

