**Closed issues are hardly revisited. Here, one may discover list of closed issues with brief description and relative link to those issues.**


**Upgrade fails with libpam-systemd**

> Upgrading packages in 14.04 release fails, due to libpam-systemd package.

* Solution: either [hold the package](./../issues/63#issuecomment-46006167) or [remove from dpkg status](./../issues/75#issuecomment-54723207) will work
* Known platform with this issue: Ubuntu 14.04 release, via [#63](./../issues/63) and [#75](./../issues/75)


**Upgrade returns dpkg error**

> Upgrading modemmanager whoopsie vsftpd packages will return dpkg errors.

* Solution: create empty files for respective files i.e. `/etc/init.d/modemmanager`, `/etc/init.d/whoopsie`, `/etc/init.d/vsftpd`, as reported by users
* Known platform with this issue: Ubuntu 14.04 release, via [#66](./../issues/66)


**Broken features in Ubuntu Mini Remix**

> For recent releases of Ubuntu Mini Remix (notably 14.04 and newer), there are two known features on Live CD that doesn't work by default: memtest and integrity-check.

* Solution: Refer to [this issue comment 56266140](./../issues/76#issuecomment-56266140)
* Known platform with this issue: Ubuntu Mini Remix 14.04 ISO image, via [#76](./../issues/76)


**QT_X11_NO_MITSHM is not set**

    * Read Configuration file: /etc/customizer.conf
    X Error: BadAccess (attempt to access private resource denied) 10
      Extension:    130 (MIT-SHM)
      Minor opcode: 1 (X_ShmAttach)
      Resource id:  0x154
    X Error: BadShmSeg (invalid shared segment parameter) 128
      Extension:    130 (MIT-SHM)
      Minor opcode: 3 (X_ShmPutImage)
      Resource id:  0x120000a
    ...

* Solution: Use `export QT_X11_NO_MITSHM=1`
* Known platform with this issue: Debian 4.3.0-1-amd64 #1 SMP Debian 4.3.3-5 (2016-01-04) x86_64 with GNOME, via [#116](./../issues/116)
* Similar issues elsewhere:
  1. https://github.com/QubesOS/qubes-issues/issues/1172
  2. https://bbs.archlinux.org/viewtopic.php?id=183617
  3. https://forums.linuxmint.com/viewtopic.php?t=209019

**More common issues**

> To be selected from [closed issues]

[closed issues]: ./../issues?q=is%3Aissue+is%3Aclosed