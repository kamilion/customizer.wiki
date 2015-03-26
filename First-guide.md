#### Users must read this before using Customizer.

These are the five essential things that users need to know least, before anything. This page aims to be comprehensive while explaining just the basics. Supporting text may be found in separate page as link.

#### 1. What is Customizer and what isn't

* Customizer is an advanced Live CD customization and remastering tool to build remix based on Ubuntu. It is also able to build from an Ubuntu derivative such as Linux Mint.

* But it isn't able to build from non-Ubuntu based, likewise Debian.

* Note that what Customizer creates is a ['remix', not distribution](https://github.com/clearkimura/Customizer/wiki/Definition).

#### 2. Who can use, ask help and why can't

* Customizer is suitable for users whom wanting to create Ubuntu-based remix for personal use and possibly for distribution when branding is properly removed--Customizer does *not* support full rebranding per se.

* When facing a problem, users may [wish to submit issue](https://github.com/clearkimura/Customizer/wiki/Issue-submission) to ask help, given the log output and description of problem are properly explained. Else, you might not be helped by anyone when information is too little.

* Remastering itself depends on users' initiatives. Customizer is merely a tool to make the remastering process easier, without going through [this lengthy instructions](https://help.ubuntu.com/community/LiveCDCustomizationFromScratch) and [creating chroot environment on Ubuntu](https://help.ubuntu.com/community/DebootstrapChroot) by users themselves.

#### 3. Which host system and ISO images are supported

* TODO: Explain the requirements.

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

#### 6. Basic workflow

1. Download an [Ubuntu Image](http://cdimage.ubuntu.com/ubuntu/releases/).
- Customize your image using Customizer. Eg. use the Customizer terminal to install/remove packages.
- Choose `rebuild` if you want to update and overwrite the *.iso file or choose `extract` if you want to generate a new one.
- Use Ubuntus `Startup Disk Creator` to create your bootable USB-stick.