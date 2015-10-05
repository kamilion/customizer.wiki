**When remastering 14.04 releases, you might encounter issues. Here are some known issues and their workarounds and fixes.**

**Ubuntu Mini Remix 14.04**

* The 14.04 32-bit ISO has broken features of `integrity-check` and `memtest`. These features [can be fixed](https://github.com/clearkimura/Customizer/issues/76#issuecomment-56266140).

**Ubuntu 14.04 and generics**

* Upgrading packages in 14.04 release fails, due to `libpam-systemd` package--either [hold the package](https://github.com/clearkimura/Customizer/issues/63#issuecomment-46006167) or [remove from dpkg status](https://github.com/clearkimura/Customizer/issues/75#issuecomment-54723207) will work.

* Upgrading `modemmanager` `whoopsie` `vsftpd` packages will return dpkg errors. Workaround is to [create empty files respectively](https://github.com/clearkimura/Customizer/issues/66), as reported by users.