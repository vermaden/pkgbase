# pkgbase(8)

FreeBSD `pkgbase(8)` upgrade tool in PKGBASE world similar to `freebsd-update(8)` command.

## Usage

```
freebsd # pkgbase
usage:
  pkgbase upgrade -r VERSION [-L] [-B]
  pkgbase patch [-L] [-B]
  pkgbase loader
  pkgbase pkgnew
  pkgbase modules
  pkgbase info
  pkgbase version
  pkgbase help

options:
  -r VERSION  FreeBSD version you want to upgrade to
  -L          omit UEFI/BIOS bootcode upgrade process
  -B          omit ZFS Boot Environment creation

hint:
  # pkgbase patch
    (above command does the same in PKGBASE world as the one below)
  # freebsd-update fetch install
```

## Example(s)

Upgrading 15.2-BETA1 to 15.2-BETA2 version.

```
freebsd # pkgbase upgrade -r 15.2-BETA2
INFO: upgrading from '15.2-BETA1' to '15.2-BETA2' version
Updating FreeBSD-ports repository catalogue...
(...)
```

Upgrading 15.2-RC2 to 15.2-RELEASE version.

```
root@test:~ # uname -prism
FreeBSD 15.2-RC2 amd64 amd64 GENERIC

root@test:~ # pkgbase upgrade -r 15.2-RELEASE
INFO: upgrading from '15.2-RC2' to '15.2-RELEASE' version
Updating FreeBSD-ports repository catalogue...
Fetching data: 100%  9286 KiB   1.1 MB/s    00:09    
Processing entries: 100%

(...)

INFO: detected ZFS based FreeBSD installation
partcode written to nda0p2
bootcode written to nda0
INFO: UEFI partition already mounted on '/boot/efi' dir
INFO: UEFI 'boot{ARCH}.efi' FreeBSD loader(8) bootcode updated for '/dev/nda0' disk
INFO: UEFI 'loader.efi' FreeBSD loader(8) bootcode updated for '/dev/nda0' disk
INFO: BIOS bootcode for '/dev/nda0' disk updated
partcode written to nda1p2
bootcode written to nda1
INFO: UEFI partition already mounted on '/boot/efi' dir
INFO: UEFI 'boot{ARCH}.efi' FreeBSD loader(8) bootcode updated for '/dev/nda1' disk
INFO: UEFI 'loader.efi' FreeBSD loader(8) bootcode updated for '/dev/nda1' disk
INFO: BIOS bootcode for '/dev/nda1' disk updated
INFO: checking for configs installed as '.pkgnew' files ...
INFO: if any files listed above - manually compare them like:
INFO:   # diff -u /etc/rc.conf /etc/rc.conf.pkgnew
INFO: and merge any necessary manual changes
INFO: you successfully finished the upgrade process
INFO: you may now restart the system with usual command
INFO:   # shutdown -r now

  hostname: test
    kernel: 15.2-RC2 (running)
    kernel: 15.2-RELEASE (installed)
  userland: 15.2-RELEASE (installed)

root@test:~ #
```


## Changelog

**1.5**
- Support hybrid ZFS Pool layouts with different disks/labels.
- Use more specific `/tmp/pkgbase.${VER_REG}` dir.
- Add more hints if `pkg(8)` fails at `FreeBSD-ports-kmods` stage.
- Workaround `pkg(8)` slow `Compressing files: ...` problem.
- Mention possible reboot to saved ZFS Boot Environment.
- Omit using repo dir with `patch` option.
- Additional checks and info/error/warn messages.
- Make code more readable where possible.

**1.4**
- Add `loader.efi` updating as specified in 15.2-RELEASE notes.

**1.3**
- Improve detection of disks when GELI is used.
- Hide pointless errors about missing `/etc/fstab` file.

**1.2**
- Add additional check it newer FreeBSD version is available.
- Add `pkgbase(8)` man page contributed by *Cristian Yxen*.

**1.1**
- Make detection around UEFI bootcode even better.

**1.0**
- Add `info` option to display versions.
- Rework checks for `devfs(5)` mount.
- Do not unmount `/boot/efi` on cleanup.
- Add `column(1)` formatting for `*.pkgnew` files.
- Use `gptzfsboot(8)` for ZFS and `gptboot(8)` for UFS bootcode.
- Make `pkgbase(8)` even more Jails aware.

**0.9**
- Add additional checks for `-r` argument.
- Check if `FreeBSD-utilities-lib32` is installed.

**0.8**
- Compare installed packages before and after.
- Do not use `/tmp/${VER_REG}` for `patch` option.
- Overcome 15.0-RELEASE https://github.com/freebsd/pkg/issues/2790 upgrade problem.

**0.7**
- Add `patch` argument that mimics `# freebsd-update fetch install` command.
- Fix repo config suffix.
- Remove pointless comments.

**0.6**
- Only check target FreeBSD version for RELEASE.
- Detect if `pkgbase(8)` is run within FreeBSD Jail.
- Check if `devfs(5)` is mounted so `pkg(8)` will work.
- Check for `allow.chflags` rights so `pkg(8)` will work.
- Add additional comments.

**0.5**
- Add `-B` option to omit ZFS Boot Environment creation and move that into `__zfsbe()` function.
- Remove `RET_VAL` variables.
- Use `getopts(1)` for arguments parsing.

**0.4**
- Add support for *-RELEASE to *-RELEASE upgrade.
- Add additional argument verification.

**0.3**
- Take care of all ZFS pool disks to update bootcode.
- Automatically Create ZFS Boot Environment on ZFS systems.
- Add version information.
- Add option to NOT update BIOS/UEFI bootcode.
- Rename `pkgbase-update(8)` into `pkgbase(8)` for simplicity.
- Add additional check if first `pkg(8)` update works.
- More information messages.
- Better checks.
- Add check for PKGBASE FreeBSD system.
  
**0.2**
- Add UFS support.
- Add PRERELEASE target support.
- Add BIOS bootcode update.
- Add comments.

**0.1**
- Initial working version.





