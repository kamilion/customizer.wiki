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
* [This comment under issue #76](https://github.com/clearkimura/Customizer/issues/76#issuecomment-56266140) explained how to fix `memtest` feature which is broken in Ubuntu Mini Remix 14.04 32-bit ISO.
* [This comment under issue #75](https://github.com/clearkimura/Customizer/issues/75#issuecomment-54748583) reminded to run `update-grub` command whenever kernel is removed from remix ISO.
* [This comment under issue #47](https://github.com/clearkimura/Customizer/issues/47#issuecomment-33342400) explained how a Debian package could be installed without using `Install DEB` feature in Customizer.
* [This comment under issue #45](https://github.com/clearkimura/Customizer/issues/45#issuecomment-33285205) explained workaround to fix newline in `/etc/casper.conf`. Valid for 3.2 releases.
* [This comment under issue #38](https://github.com/clearkimura/Customizer/issues/38#issuecomment-30726752) suggested alternative methods to work on two remix projects at same time.
* [This comment under issue #33](https://github.com/clearkimura/Customizer/issues/33#issuecomment-25294296) explained the changes made in Xephyr session will be copied to the "default" home directory in `$WORKDIR/etc/skel`. Valid for 3.2 releases.
* Installation from Live CD could fail when using certain virtual disk format, is explained in [another comment from issue #29](https://github.com/clearkimura/Customizer/issues/29#issuecomment-30635729).
* [This comment under issue #29](https://github.com/clearkimura/Customizer/issues/29#issuecomment-68185859) explained one of reasons why `ubiquity` installer failed to do installation from Live CD.