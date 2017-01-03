**Closed issues are hardly revisited. Here, one may discover list of closed issues in one-line text with relative link to those issues.**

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

Solution:
- Use `export QT_X11_NO_MITSHM=1`

Known platform with this issue:
- Debian 4.3.0-1-amd64 #1 SMP Debian 4.3.3-5 (2016-01-04) x86_64 with GNOME, via [#116](./../issues/116)

Similar issue in other projects:
- https://github.com/QubesOS/qubes-issues/issues/1172
- https://bbs.archlinux.org/viewtopic.php?id=183617
- https://forums.linuxmint.com/viewtopic.php?t=209019

**More common issues**

> To be selected from [closed issues]

[closed issues]: ./../issues?page=2&q=is%3Aissue+is%3Aclosed