# disk — disk inventory and space

`disk` inspects and manipulates disks and volumes, converts sizes, and reports free/used space.
Mounting, ejecting and imaging change the system; listing and space reports are read-only.

## Guided steps

#### Step 1 — show free space on mounted volumes

**What this does:** run the system's disk-usage report for mounted filesystems. Read-only.

```bash
disk space.free
```

**What you should see:** a `Filesystem Size Used Avail Use% Mounted on` table.

#### Step 2 — list known disks

**What this does:** list the disks the tool can see on this host. Read-only.

```bash
disk list
```

**What you should see:** one line per disk/device with its identifier and size (the exact columns
depend on the platform).

#### Step 3 — convert sizes

**What this does:** convert between bytes and larger units without doing any I/O. Read-only.

```bash
disk calc.bytes.from.gb 10
disk calc.bytes.to.gb 10737418240
```

**What you should see:** the byte value for 10 GB, then the GB value for 10 GiB.

## Command reference

| Method | Parameters | What it does |
|---|---|---|
| `disk.space.free` | | free space on mounted volumes |
| `disk.space.used` | | used space summary |
| `disk.list` / `disk.list.by` | | list disks / group them |
| `disk.discover` | | discover attached disks |
| `disk.find` / `disk.find.dir` / `disk.find.file` | | locate devices/files |
| `disk.get` | | one disk property |
| `disk.name2device` | | map a name to its device |
| `disk.calc.bytes.from.kb` / `.mb` / `.gb` / `.tb` | `<value>` | convert to bytes |
| `disk.calc.bytes.to.kb` / `.mb` / `.gb` / `.tb` | `<value>` | convert from bytes |
| `disk.image` | | create/restore a disk image (**⚠ destructive**) |
| `disk.eject` | | eject a volume (**⚠ destructive**) |
| `disk.automount` | | configure automount (**⚠ changes the host**) |
| `disk.restore.linux` | | restore a Linux disk (**⚠ destructive**) |
| `disk.install.raid.support` / `.install.samba.support` | | install extra support packages (**⚠ installs**) |

## Common mistakes

- Running `disk image`, `disk eject`, `disk.restore.linux` or `disk.automount` on a real machine:
  these can destroy data or change boot behavior. Test on a disposable VM.
- Using `disk list` on Linux and expecting macOS `diskutil` output: columns and device names differ
  by platform (`disk.list.linux` / `disk.list.darwin` are the platform files).
- Confusing decimal vs binary units: the `calc.bytes.to.gb` family uses the tool's fixed definition;
  check the result rather than assuming.

Full reference: [disk.md](../../disk.md).
