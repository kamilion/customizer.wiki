#### Generic help for using Customizer and Linux remastering.

Customizer looks and features may have changed following its first release in 2010. Even after rewritten in Python for recent release, Customizer core features remain the same. Do spend some time with these learning materials.

#### Basic workflow using Customizer

1. Download an [Ubuntu Image](http://cdimage.ubuntu.com/ubuntu/releases/).
2. Customize your image using Customizer. Eg. use the Customizer terminal to install/remove packages.
3. Choose `rebuild` if you want to update and overwrite the *.iso file or choose `extract` if you want to generate a new one.
4. Use Ubuntus `Startup Disk Creator` to create your bootable USB-stick.

#### Customizer 3.1 in action

* [Download HD video](http://dl.dropbox.com/u/54183088/out-4.ogv) (14:05 mins, 1280x1024 pixels, Theora, 103.5 MB)
* [Download SD video](http://dl.dropbox.com/u/54183088/out-4_small_size.mpg) (14:01 mins, 640x514 pixels, MPEG1, 64.9 MB)

#### Linux remastering help

* How to create a [minimalist ISO](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO)
* Ubuntu Mini Remix 14.04 32-bit ISO has some broken features; The `integrity-check` has no workaround yet, but `memtest` [can be fixed](https://github.com/clearkimura/Customizer/issues/76#issuecomment-56266140).
* Whenever kernel is updated and older one is removed, make sure `update-grub` command is run, [otherwise cannot login into Live CD](https://github.com/clearkimura/Customizer/issues/75#issuecomment-54748583).
* Without using `Install DEB` feature in Customizer, a Debian package could still be installed [by using `gdebi` this way](https://github.com/clearkimura/Customizer/issues/47#issuecomment-33342400).
* The newline in `/etc/casper.conf` [has a workaround](https://github.com/clearkimura/Customizer/issues/45#issuecomment-33285205). Valid for 3.2 releases.
* Working on two remix projects at same time [with virtual machine or dual monitor](https://github.com/clearkimura/Customizer/issues/38#issuecomment-30726752).
* Changes made in Xephyr session will be copied to the "default" home directory in `$WORKDIR/etc/skel` [has been demystified](https://github.com/clearkimura/Customizer/issues/33#issuecomment-25294296). Valid for 3.2 releases.
* Installation from Live CD could fail when [packages are not updated correctly](https://github.com/clearkimura/Customizer/issues/29#issuecomment-68185859) or, when [using certain virtual disk format](https://github.com/clearkimura/Customizer/issues/29#issuecomment-30635729).
* Upgrading packages in 14.04 release fails, due to `libpam-systemd` package--either [hold the package](https://github.com/clearkimura/Customizer/issues/63#issuecomment-46006167) or [remove from dpkg status](https://github.com/clearkimura/Customizer/issues/75#issuecomment-54723207) will work.