**Users should read this before using Customizer. Details have been moved into separate pages for simplicity.**

> **Contents**
> 
> [Three things to know](https://github.com/clearkimura/Customizer/wiki/First-guide#three-things-to-know)
> 
> 1. [How remastering works in Customizer](https://github.com/clearkimura/Customizer/wiki/First-guide#1-how-remastering-works-in-customizer)
> 2. [How to install Customizer](https://github.com/clearkimura/Customizer/wiki/First-guide#2-how-to-install-customizer)
> 3. [How to run and configure Customizer](https://github.com/clearkimura/Customizer/wiki/First-guide#3-how-to-run-and-configure-customizer)
> 
> [Ready for remastering?](https://github.com/clearkimura/Customizer/wiki/First-guide#ready-for-remastering)

### Three things to know

#### 1. How remastering works in Customizer

* Customizer creates an Ubuntu-based [remix](https://github.com/clearkimura/Customizer/wiki/Definition) using any supported ISO images with absence of [full rebranding](https://github.com/clearkimura/Customizer/wiki/Rebranding) support.

* Remastering in Customizer *doesn't* require users to follow [this lengthy instructions](https://help.ubuntu.com/community/LiveCDCustomizationFromScratch) and [creating chroot environment on Ubuntu](https://help.ubuntu.com/community/DebootstrapChroot) by themselves.

* Users are expected to know at least [`apt-get`](http://linux.die.net/man/8/apt-get) and some command-line tools, because graphical method is often limited in chroot environment.

* The general workflow:

   1. User installs and runs Customizer on a [supported host system](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems).
   2. User selects a [supported ISO image](https://github.com/clearkimura/Customizer/wiki/Supported-images); Customizer extracts to the working directory.
   3. After extract, Customizer checks features available on the ISO image.
   4. User can do customization using [these features](https://github.com/clearkimura/Customizer/wiki/Features).
   5. User rebuilds ISO, which Customizer compresses into a new ISO image.
   6. User can test run this new ISO image in QEMU or any virtual machine.

* Customizer is merely a tool to make remastering easier for users. On the contrary, remastering process itself depends on users' initiatives.

#### 2. How to install Customizer

* The following method is recommended for host systems with `dpkg` support. For alternate methods, see [Installation](https://github.com/clearkimura/Customizer/wiki/Installation) page.

* First, install optimal dependencies:

   ```
   sudo apt-get install git build-essential fakeroot make binutils g++ python python-dev python-qt4 pyqt4-dev-tools squashfs-tools xorriso x11-xserver-utils xserver-xephyr qemu-kvm dpkg-dev debhelper qt4-dev-tools qt4-linguist-tools --no-install-recommends
   ```

   > **REMARKS** Installing `python` meta package will pull `python2.7` anyway. This [should remain relevant](http://legacy.python.org/dev/peps/pep-0394/#abstract), as quoted by [this Ubuntu Wiki](https://wiki.ubuntu.com/Python/3).


* Second, download latest release from **master** branch and install via `dpkg`:

   ```
   wget https://github.com/clearkimura/Customizer/archive/master.tar.gz
   tar zxvf master.tar.gz
   cd Customizer-master
   make deb
   cd
   sudo dpkg -i *.deb
   ```

* The installation is now complete. If you wish to remove Customizer later, run `sudo dpkg -r customizer` from Terminal.

#### 3. How to run and configure Customizer

* Run the command-line interface (CLI) from Terminal:

  ```
  sudo customizer -h
  ```

* Run the graphical user interface (GUI) from Terminal:

  ```
  sudo customizer-gui
  ```

* For alternate methods, you can also run the graphical user interface (GUI) from application menu or application launcher of your choice. This method varies according to your Desktop Environment, which is why not shown here.

* For basic configuration, edit `/etc/customizer.conf` file using Text Editor of your choice. This file contains settings which can be configured directly from the graphical user interface (GUI), in the **Settings** tab.

* For additional option, edit `/usr/share/customizer/exclude.list` file. This file contains listing of least useful files on the extracted ISO image. When user rebuilds ISO, Customizer will delete the files according to this listing.

### Ready for remastering?

For basic workflow using Customizer and generic help, visit [Tutorials](https://github.com/clearkimura/Customizer/wiki/Tutorials) page.