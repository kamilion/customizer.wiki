#### Users should read this before using Customizer.

You need to know just three things below. Details have been moved into separate pages, making this guide as most comprehensive resource.

> **Contents**
> 
> 1. [How remastering works in Customizer?](https://github.com/clearkimura/Customizer/wiki/First-guide#1-how-remastering-works-in-customizer)
> 2. [How to install Customizer](https://github.com/clearkimura/Customizer/wiki/First-guide#2-how-to-install-customizer)
> 3. [How to run and configure Customizer](https://github.com/clearkimura/Customizer/wiki/First-guide#3-how-to-run-and-configure-customizer)
> 
> [Ready for remastering?](https://github.com/clearkimura/Customizer/wiki/First-guide#ready-for-remastering)

#### 1. How remastering works in Customizer?

* Customizer creates an Ubuntu-based [remix](https://github.com/clearkimura/Customizer/wiki/Definition) using any supported ISO images with absence of [full rebranding](https://github.com/clearkimura/Customizer/wiki/Rebranding) support.

* Remastering in Customizer *doesn't* require users to follow [this lengthy instructions](https://help.ubuntu.com/community/LiveCDCustomizationFromScratch) and [creating chroot environment on Ubuntu](https://help.ubuntu.com/community/DebootstrapChroot) by themselves.

* Users are expected to know at least [`apt-get`](http://linux.die.net/man/8/apt-get) and some command-line tools, because graphical method is often limited in chroot environment.

* The general workflow:

   1. User installs Customizer to a [supported host system](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems).
   2. User selects a [supported ISO image](https://github.com/clearkimura/Customizer/wiki/Supported-images); Customizer extracts to the working directory.
   3. After extract, Customizer enables some features available on the ISO image.
   4. User can do customization from Terminal, Desktop (X-nested session) and such.
   5. User rebuilds ISO, which Customizer compresses into a new ISO image.
   6. After rebuild, the new ISO image can be tested in QEMU or any virtual machine.

* Customizer is merely a tool to make remastering easier for users. On the contrary, remastering process itself depends on users' initiatives.

   > MEMO: still in progress

***
Old text begins

* Customizer is an advanced Live CD customization and remastering tool to build remix based on Ubuntu. It is also able to build from an Ubuntu derivative such as Linux Mint.

* But it isn't able to build from non-Ubuntu based, likewise Debian.

* Note that what Customizer creates is a ['remix', not distribution](https://github.com/clearkimura/Customizer/wiki/Definition).

* Customizer is suitable for users whom wanting to create Ubuntu-based remix for personal use and possibly for distribution when branding is properly removed--Customizer does *not* support [full rebranding](https://github.com/clearkimura/Customizer/wiki/Rebranding) per se.

* When facing a problem, users may [wish to submit issue](https://github.com/clearkimura/Customizer/wiki/Issue-submission) to ask help, given the log output and description of problem are properly explained. Else, you might not be helped by anyone when information is too little.

* Customizer is merely a tool to make remastering easier, without having users to follow [this lengthy instructions](https://help.ubuntu.com/community/LiveCDCustomizationFromScratch) and [creating chroot environment on Ubuntu](https://help.ubuntu.com/community/DebootstrapChroot) by themselves.

* Remastering itself depends on users' initiatives. Period.

* Customizer supports host system running any UNIX and UNIX-like (Linux, BSD) operating system. See the [list of well-tested host system](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems).

* Supported ISO images are the official Ubuntu and its derivatives' Live CD, of any releases, which has support at present. See the [list of images](https://github.com/clearkimura/Customizer/wiki/Supported-images) and [issue #76](https://github.com/clearkimura/Customizer/issues/76).

* Unsupported ISO images are minimal CD, alternate install CD and Debian releases. See the [difference between these images](https://github.com/clearkimura/Customizer/wiki/Different-images)

old text ends
***

#### 2. How to install Customizer

* First, install optimal dependencies

   ```
   sudo apt-get install build-essential fakeroot make binutils g++ python python-dev python-qt4 pyqt4-dev-tools squashfs-tools xorriso x11-xserver-utils xserver-xephyr qemu-kvm dpkg-dev debhelper qt4-dev-tools qt4-linguist-tools --no-install-recommends
   ```

* Second, download latest release from **master** branch and install via `dpkg`

   ```
   wget https://github.com/clearkimura/Customizer/archive/master.tar.gz
   tar zxvf master.tar.gz
   cd Customizer-master
   make deb
   cd
   sudo dpkg -i *.deb
   ```

  > Due to `git` not included in optimal dependencies, you might see several errors when running `make deb` command. Even so, there is no problem for running and using Customizer. This may be amended later.

* For alternate methods, see [Installation](https://github.com/clearkimura/Customizer/wiki/Installation) page.

#### 3. How to run and configure Customizer

* Run the command-line interface (CLI) from Terminal

  ```
  sudo customizer -h
  ```

* Run the graphical user interface (GUI) from Terminal

  ```
  sudo customizer-gui
  ```

* For alternate methods, you can also run the graphical user interface (GUI) from application menu or application launcher of your choice. This method varies according to your Desktop Environment, which is why not shown here.

* For basic configuration, edit `/etc/customizer.conf` file using Text Editor of your choice. This file contains settings which can be configured directly from the graphical user interface (GUI), in the **Settings** tab.

* For additional option, edit `/usr/share/customizer/exclude.list` file.

#### Ready for remastering?

For basic workflow using Customizer and generic help, visit [Tutorials](https://github.com/clearkimura/Customizer/wiki/Tutorials) page.