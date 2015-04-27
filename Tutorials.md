#### Generic help for using Customizer and Linux remastering.

Customizer looks and features may have changed following its first release in 2010. Even after rewritten in Python for recent release, Customizer core features remain the same. Do spend some time with these learning materials.

#### Basic workflow using Customizer

1. Download an [Ubuntu Image](http://cdimage.ubuntu.com/ubuntu/releases/).
2. Customize your image using Customizer. Eg. use the Customizer terminal to install/remove packages.
3. Choose `rebuild` if you want to update and overwrite the *.iso file or choose `extract` if you want to generate a new one.
4. Use Ubuntus `Startup Disk Creator` to create your bootable USB-stick.

   > The newer release of Ubuntu ISO image is *incompatible* to be used with older release of `Startup Disk Creator`--bug [1325801](https://bugs.launchpad.net/ubuntu/+source/usb-creator/+bug/1325801)

#### Customizer 3.1 in action

* [Download HD video](http://dl.dropbox.com/u/54183088/out-4.ogv) (14:05 mins, 1280x1024 pixels, Theora, 103.5 MB)
* [Download SD video](http://dl.dropbox.com/u/54183088/out-4_small_size.mpg) (14:01 mins, 640x514 pixels, MPEG1, 64.9 MB)

#### Linux remastering help

* How to create a [minimalist ISO](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO)
* Some [common mistakes](https://github.com/clearkimura/Customizer/wiki/Common-mistakes) when remastering.
* [Help for 14.04 releases](https://github.com/clearkimura/Customizer/wiki/Help-for-14.04).
* Without using `Install DEB` feature in Customizer, a Debian package could still be installed [by using `gdebi` this way](https://github.com/clearkimura/Customizer/issues/47#issuecomment-33342400).
* The newline in `/etc/casper.conf` [has a workaround](https://github.com/clearkimura/Customizer/issues/45#issuecomment-33285205). Valid for 3.2 releases.
* Working on two remix projects at same time [with virtual machine or dual monitor](https://github.com/clearkimura/Customizer/issues/38#issuecomment-30726752).
* Changes made in Xephyr session will be copied to the "default" home directory in `$WORKDIR/etc/skel` [has been demystified](https://github.com/clearkimura/Customizer/issues/33#issuecomment-25294296). Valid for 3.2 releases.