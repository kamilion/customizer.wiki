####Users must read this before using Customizer.

> Should replace **MEMO** with introductory text here, the purpose of this page.

> **MEMO** Reviving idea of "A first guide to Customizer", as brought up in E-mail during late-2012. Adapting concept from legacy user guide (quick guides) and selective contents from FAQ page (and unclutter FAQ itself).

####1. What is Customizer and what isn't

* Customizer is an advanced Live CD customization and remastering tool to build remix based on Ubuntu. It is also able to build from an Ubuntu derivative such as Linux Mint.

* But it isn't able to build from non-Ubuntu based, likewise Debian.

* Note that what Customizer creates is a ['remix', not distribution](https://github.com/clearkimura/Customizer/wiki/Definition).

####2. Who can use, ask help and why can't

* TODO: Explain based on official user guide (legacy), and explain for Customizer issues and what can't be asked here...

####3. Which host system and ISO images are supported

* TODO: Explain the requirements.

####4. How to install Customizer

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

* For alternate methods, see [Installation](https://github.com/clearkimura/Customizer/wiki/Installation) page.

####5. How to run and configure Customizer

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