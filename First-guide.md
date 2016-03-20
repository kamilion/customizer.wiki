**Probably the most concisely written guide for Customizer (revision in progress)**

This secondary paragraph to explain, "What user will expect and achieve by following this guide?"

#### 1. What to prepare

Before installing and running Customizer, user is advised to prepare the following.

* able to use command line i.e. [`apt-get`](http://linux.die.net/man/8/apt-get), [`dpkg`](http://linux.die.net/man/1/dpkg) and Bash shell built-in commands
* a computer with [the minimum requirements](https://github.com/clearkimura/Customizer/wiki/FAQ#1-what-are-the-minimum-requirements)
* a host system running Ubuntu or [any supported host system](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems)
* a Live CD of Ubuntu or [any supported ISO image](https://github.com/clearkimura/Customizer/wiki/Supported-images)

User is also advised to use the **same release and architecture** of both host system and Live CD, but *not* necessarily be the same operating system. For example, user can run Xubuntu 14.04 32-bit host system and remaster Ubuntu Mini Remix 14.04 32-bit ISO image.

#### 2. How to install

The following method will install the latest release from **master** branch, for host systems with dpkg support. For other releases and methods, see [Installation](https://github.com/clearkimura/Customizer/wiki/Installation) page.

First, install optimal dependencies:

```
sudo apt-get install git build-essential fakeroot make binutils g++ python python-dev python-qt4 pyqt4-dev-tools squashfs-tools xorriso x11-xserver-utils xserver-xephyr qemu-kvm dpkg-dev debhelper qt4-dev-tools qt4-linguist-tools --no-install-recommends
```

> Installing `python` meta package will pull `python2.7` anyway. This [should remain relevant](http://legacy.python.org/dev/peps/pep-0394/#abstract), as quoted by [this Ubuntu Wiki](https://wiki.ubuntu.com/Python/3).


Second, download and install the latest release:

```
wget https://github.com/clearkimura/Customizer/archive/master.tar.gz
tar zxvf master.tar.gz
cd Customizer-master
make deb
cd
sudo dpkg -i *.deb
```

The installation is now complete. Later if you wish to remove Customizer, run `sudo dpkg -r customizer` from Terminal.

#### 3. How to run

Run the command-line interface (CLI) from Terminal:

```
sudo customizer -h
```

Run the graphical user interface (GUI) from Terminal:

```
sudo customizer-gui
```

Alternatively, you can also run the graphical user interface (GUI) from application menu or application launcher of your choice.

For basic configuration, look in the **Settings** tab in Customizer GUI. Or, edit `/etc/customizer.conf` file in a text editor.

### Ready for remastering?

For basic workflow using Customizer and generic help, visit [Tutorials](https://github.com/clearkimura/Customizer/wiki/Tutorials) page.