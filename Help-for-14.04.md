#### Some hints for remastering 14.04 releases.

* Ubuntu Mini Remix 14.04 32-bit ISO has some broken features; The `integrity-check` has no workaround yet, but `memtest` [can be fixed](https://github.com/clearkimura/Customizer/issues/76#issuecomment-56266140).

* Upgrading packages in 14.04 release fails, due to `libpam-systemd` package--either [hold the package](https://github.com/clearkimura/Customizer/issues/63#issuecomment-46006167) or [remove from dpkg status](https://github.com/clearkimura/Customizer/issues/75#issuecomment-54723207) will work.

* Similarly, upgrading `modemmanager`, `whoopsie`, `vsftpd` packages will return dpkg errors. Workaround is to [create empty files for respective packages](https://github.com/clearkimura/Customizer/issues/66), as reported by users.