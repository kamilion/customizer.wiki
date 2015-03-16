####Alternate methods to install Customizer for power users.

The recommended installation method has been explained in the [first guide](https://github.com/clearkimura/Customizer/wiki/First-guide). But if the method somehow didn't work, if you want to work *without* package manager support, reduce dependencies and installation size, then this page may be useful.

####Install via `git`

```
git clone --depth=1 https://github.com/clearkimura/Customizer
make ELEVATOR=pkexec
sudo make install
```

**IMPORTANT** If you do not have [PolicyKit](http://www.freedesktop.org/wiki/Software/polkit/) on your system, you can replace `pkexec` with `gksu`, `kdesu`, `kdesudo` or any other alternative.

####Install via `make install`

```
wget https://github.com/clearkimura/Customizer/archive/master.tar.gz
tar zxvf master.tar.gz
cd Customizer-master
make && sudo make install
```

####Install from PPA

The PPA method is included for reference. This method may be used as last resort, but users might be disappointed because the package is 3.2 release which is outdated.