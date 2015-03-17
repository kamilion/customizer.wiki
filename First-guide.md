####Users must read this before using Customizer.

> Should replace **MEMO** with introductory text here, the purpose of this page.

> **MEMO** Reviving idea of "A first guide to Customizer", as brought up in E-mail during late-2012. Adapting concept from legacy user guide (quick guides) and selective contents from FAQ page (and unclutter FAQ itself).

####1. What is Customizer (and what isn't)

Customizer is an advanced Live CD customization and remastering tool to build remix based on Ubuntu. It is also able to build from an Ubuntu derivative such as Linux Mint (but it isn't able to build from *other* than Ubuntu and its derivatives, likewise Debian). Note that what Customizer creates is a ['remix', not distribution](https://github.com/clearkimura/Customizer/wiki/Definition).

####2. Who can use and ask help (and who can't)

Explain based on official user guide (legacy), and explain for Customizer issues and what can't be asked here...

####3. Which host system and ISO images are supported

Explain the requirements.

####4. How to install Customizer

Users shall do two things in order: install the dependencies, then download and install Customizer from **master** branch. The included `--no-install-recommends` option will omit additional packages thus, significantly reduces download size.

* Install dependencies

   ```
   sudo apt-get install build-essential fakeroot make binutils g++ python python-dev python-qt4 pyqt4-dev-tools squashfs-tools xorriso x11-xserver-utils xserver-xephyr qemu-kvm dpkg-dev debhelper qt4-dev-tools qt4-linguist-tools --no-install-recommends
   ```

* Download and install Customizer from **master** branch

   ```
   wget https://github.com/clearkimura/Customizer/archive/master.tar.gz
   tar zxvf master.tar.gz
   cd Customizer-master
   make deb
   sudo dpkg -i *.deb
   ```

The recommended method above has been tested and install was successful on 12.04 and 14.04 host systems, so most likely will work for any users. For alternate methods, see [Installation](https://github.com/clearkimura/Customizer/wiki/Installation) page.

####5. How to run and configure Customizer

Show for two cases: CLI and GUI.

...

#####This page is work in progress.