####Alternate methods to install Customizer for power users.

The recommended installation method has been explained in the [first guide](https://github.com/clearkimura/Customizer/wiki/First-guide#4-how-to-install-customizer). But if the method somehow didn't work, if you want to work *without* package manager support, or if you disagree with the earlier method, then this page may be useful.

* For users whom want to install latest release using alternate method, you must first follow **Install minimal dependencies**, then only follow instructions under **Install via `make install`** or **Install via `git`**.

* For users whom want to install 3.2 releases, follow instructions under **Install using script** or **Install from PPA** directly.

***
####Install minimal dependencies

```
sudo apt-get install build-essential fakeroot make binutils gcc g++ python2.7 python2.7-dev python-qt4 pyqt4-dev-tools squashfs-tools xorriso x11-xserver-utils xserver-xephyr qemu
```

**OPTIONAL** Include `--no-install-recommends` at the end of command above to install these dependencies without additional packages.

***
####Install via `make install`

```
wget https://github.com/clearkimura/Customizer/archive/master.tar.gz
tar zxvf master.tar.gz
cd Customizer-master
sudo make LRELEASE=true
sudo touch tr/fake.qm
sudo make install
```

***
####Install via `git`

```
sudo apt-get install git
git clone --depth=1 https://github.com/clearkimura/Customizer
make ELEVATOR=pkexec
sudo make install
```

**IMPORTANT** If you do not have [PolicyKit](http://www.freedesktop.org/wiki/Software/polkit/) on your system, you can replace `pkexec` with `gksu`, `kdesu`, `kdesudo` or any other alternative.

**REMARKS** If installation fails, run the last three lines of `sudo [...]` commands in earlier method. More details refer to [issue #85](https://github.com/clearkimura/Customizer/issues/85).

***
####Install using script

```
wget https://dl.dropboxusercontent.com/u/54183088/install.sh
chmod +x install.sh
sudo ./install.sh -b gambas3 -i
```

**BE CAREFUL** The using script method is included for reference. This method may be used to install 3.2.3 release from **gambas3** branch--means outdated.

***
####Install from PPA

```
sudo add-apt-repository ppa:customizer-dev-team/stable
sudo apt-get update
sudo apt-get install customizer
```

**IMPORTANT** To install on 12.10 and 13.10, replace the PPA path with `ppa:customizer-dev-team/devel` after the `add-apt-repository` command in the first line.

**BE CAREFUL** The PPA method is included for reference. This method may be used as last resort, but the provided packages are 3.2 releases--means outdated.