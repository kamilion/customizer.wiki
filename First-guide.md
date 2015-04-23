#### Users should read this before using Customizer.

These are the five essential things that users need to know least, before anything. This page aims to be comprehensive while explaining just the basics. Supporting text may be found in separate page as link.

* TODO: Try to further simplify from "five" to just "three" essential things. First guide should be as easy as 1-2-3. Go easy on users.

#### 1. What is Customizer and what isn't

* Customizer is an advanced Live CD customization and remastering tool to build remix based on Ubuntu. It is also able to build from an Ubuntu derivative such as Linux Mint.

* But it isn't able to build from non-Ubuntu based, likewise Debian.

* Note that what Customizer creates is a ['remix', not distribution](https://github.com/clearkimura/Customizer/wiki/Definition).

#### 2. Who can use, ask help and why can't

* Customizer is suitable for users whom wanting to create Ubuntu-based remix for personal use and possibly for distribution when branding is properly removed--Customizer does *not* support [full rebranding](https://github.com/clearkimura/Customizer/wiki/Rebranding) per se.

* When facing a problem, users may [wish to submit issue](https://github.com/clearkimura/Customizer/wiki/Issue-submission) to ask help, given the log output and description of problem are properly explained. Else, you might not be helped by anyone when information is too little.

* Customizer is merely a tool to make remastering easier, without having users to follow [this lengthy instructions](https://help.ubuntu.com/community/LiveCDCustomizationFromScratch) and [creating chroot environment on Ubuntu](https://help.ubuntu.com/community/DebootstrapChroot) by themselves.

* Remastering itself depends on users' initiatives. Period.

#### 3. Which host system and ISO images are supported

* Customizer supports host system running any UNIX and UNIX-like (Linux, BSD) operating system. See the [list of well-tested host system](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems).

* Supported ISO images are the official Ubuntu and its derivatives' Live CD, of any releases, which has support at present. See the [list of images](https://github.com/clearkimura/Customizer/wiki/Supported-images) and [issue #76](https://github.com/clearkimura/Customizer/issues/76).

* Unsupported ISO images are minimal CD, alternate install CD and Debian releases. See the [difference between these images](https://github.com/clearkimura/Customizer/wiki/Different-images)

#### 4. How to install Customizer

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

#### 5. How to run and configure Customizer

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