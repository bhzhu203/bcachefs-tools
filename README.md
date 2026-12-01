bcachefs-tools
==============
Userspace tools and docs for bcachefs

Bcachefs is an advanced new filesystem for Linux, with an emphasis on reliability and robustness
and the complete set of features one would expect from a modern filesystem.

This is the official development repository for bcachefs — the userspace
tools, the documentation, and the filesystem source itself. bcachefs is
maintained out of mainline and ships as a DKMS kernel module built from this
tree. To build it into a kernel source tree instead (`CONFIG_BCACHEFS_FS`),
run [scripts/install-to-kernel.sh](./scripts/install-to-kernel.sh), which
copies `fs/` into `<kernel>/fs/bcachefs/` and `os/` into `<kernel>/fs/os/`
(the module builds `../os/linux_kernel` relative to `fs/bcachefs`) and wires
it into the kernel build.

Fork changes over upstream
--------------------------

This fork carries stability work for large snapshot deletion and HDD
deployments, layered on upstream bcachefs — currently rebased onto upstream
`0a4ba5033` (2026-11-19). The fork is 10 commits over that base; this
section's own documentation commit aside, they are the groups below. The
pre-rebase history is preserved in this repo as the `backup-261123` branch.

### Snapshot deletion: batched migration, pacing, damage walk

Deleting a snapshot with millions of keys used to pin the system for days:
a transaction per key monopolized the journal and btree IO, copygc was
dragged into the invalidation storm, and data movers relocated extents that
were about to disappear anyway.

- **Batched migrations**: keys are staged per transaction up to an update
  cap (128 for extents, 256 elsewhere) and a transaction-memory watermark
  (`snapshot_delete_mem_div`, default 16) that halves on ENOMEM and is
  remembered per filesystem in `key_mem_watermark`. Extent triggers
  allocate backpointer and disk accounting updates at commit, after the
  staging watermark is checked, so the queued-update cap is separate from
  it. The migration-target iterator is created once and repositioned across
  keys, instead of paying a fresh root-to-leaf lookup per key.
- **Pacing**: migration is rate limited to 50K keys/s while the backlog of
  dying snapshot nodes is below 4 (steady state) and unthrottled above it —
  deletion falling behind must catch up. Only keys migrated or dropped
  count, never scanned keys, and the pass never sleeps before mount
  completes.
- **Damage btree**: the inode-indexed scan can't see inherited damage — an
  ancestor's file has no inode key at that exact position — so the damage
  btree is walked directly after the per-btree passes.
- **Data movers**: extents owned by a snapshot being deleted are skipped
  (`snapshot_is_deleted()`), instead of being moved out of the way only to
  be freed.
- **copygc coordination**: the fragmentation allowance widens from 1/2 to
  3/4 of free space while a deletion pass runs, except on a device at or
  under the normal reserve — allocations parked there need copygc to keep
  moving. Unproductive copygc runs during a deletion back off (1s doubling
  to 30s; 1s if any device is starved) instead of spinning. A finished
  deletion pass kicks copygc once, because the allocator only kicks copygc
  when a bucket is freed — which is exactly what is not happening while
  allocations are parked.
- **Runtime toggle**: the `snapshot_delete_v2` module param selects the v2
  scan over the v1 per-key path.

### Correctness fixes carried from the fork

- nocow + unwritten extents under ENOSPC: fallocate reserves instead, and
  unwritten pointers fall back to COW — otherwise data is written in place
  but the key stays unwritten, and reads return zeroes
- writeback_timeout eviction self-deadlock: don't cancel the timer from
  within its own work
- readdir's iterator now actually prefetches — the flag was dropped at
  iterator creation
- runtime `dev_readahead` changes recalculate capacity immediately
- recovery passes are timed in the filesystem's time stats

### Module version

`make install_dkms` and `scripts/install-to-kernel.sh` record the
checkout's `git describe`; the module prints it on load. An in-tree
install snapshots it to `.bcachefs-git-version`, since a kernel source tree
isn't a git repo.

### install-to-kernel.sh

Stages `os/linux_kernel` and `os/*.rs` as `<kernel>/fs/os/`, and excludes
userspace build artifacts (`.o`, `.*.cmd`, …) from the copy.


This repo primarily consists of the following:

- bcachefs tool, the reason this repo exists.
- {mkfs,mount,fsck}.bcachefs utils, which is just wrappers calling the corresponding subcommands
  in the main tool
- docs in the form of man-pages and a user manual

Please refer to the main site for [getting started](https://bcachefs.org/#Getting_started)
An in-depth user manual is (also) found on the [official website](https://bcachefs.org/#Documentation)

Version semantics
-----------------

The tools relies on an expected disk format structure which is reflected by your current kernel version.
Disk format can be upgraded or downgraded automatically by the kernel, if needed.

- Any patch-level change means no disk format change
- Any minor-level change means a potential disk format change which **is not breaking**
- Any major-level change means **breaking changes**

Build and install
-----------------

Refer to [INSTALL.md](./INSTALL.md)

Bug reports and contributions
-----------------------------

- GitHub issues for bug reports and focused feature requests
- GitHub Discussions for support questions and general usage discussion
- The official mailing list, linux-bcachefs@vger.kernel.org
- IRC: #bcache on OFTC (irc.oftc.net). Note that IRC messages can be easily missed.
