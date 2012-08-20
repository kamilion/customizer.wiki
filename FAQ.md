## Frequently Asked Questions
### What Customizer can (or cannot) do?
It can build Ubuntu-based remix on top of existing ISO images (but it cannot build remix from scratch i.e. without using supported ISO images). You can choose desktop enviroment of choice, install standalone DEB and available packages from repository and test your remix in Live session. Customizer can change syslinux splash, Live CD user/host name and more. However, it does not support full rebranding because it may break something, such as apt-extensions.

### How can I install Customizer?
Follow the 3-step installation in our [quick guide](https://docs.google.com/document/d/1MF-GZYX90E4JKHGtnAKK3LHFYVV3ArC641QFOr3lgNU/edit). Or, you can read [the complete instructions](https://github.com/fluxer/Customizer/wiki/Install). From 3.0.7, Customizer can be installed using script. Debian, U/K/X/Lubuntu, Linux Mint, Arch Linux users are recommended to use the script. In addition, Ubuntu users can choose to install via PPA.

### What ISO images are supported by Customizer?
Any regular Ubuntu, Kubuntu, Lubuntu, Xubuntu and other Ubuntu based ISO images. The smallest Ubuntu ISO image available is Ubuntu-Mini-Remix, from which you can start building your remix. Mini ISOs and Alternative ISO images are not supported.

### Where can I find ISO images which I can customize?
You can find a small list under ["Links" page](https://github.com/fluxer/Customizer/wiki/Links).

### Since Ubuntu is based on Debian, can I customize Debian Live ISO images with Customizer?
No. Although Debian and Ubuntu use squashed filesystem, the directory structure of their Live CD images are different, which is why Customizer cannot handle it. If you want to build your own Debian based Live CDs then look into [live-build] (http://live.debian.net/) project. Also, [Debian Wiki] (http://wiki.debian.org/LiveCD) has some clues for generating Debian-based Live CD.

### Which releases of Ubuntu are supported by Customizer?
Lucid Lynx, Maverick Meerkat, Natty Narwhal, Oneiric Ocelot or any releases which are supported by Ubuntu community at present. Anything older than Lucid (10.04) is not supported.

### I can't install my Live CD to my hard disk, how to make it installable?
You need a simple Linux installer, Ubiquity. When you boot your Live CD, it creates a launcher on Desktop and another launcher under `System` menu. To install Ubiquity, you must logged as root or administrator. Else, append `sudo` to the commands below.

For GNOME environment, install the GTK frontend:

    apt-get install ubiquity ubiquity-frontend-gtk

For KDE environment, install KDE frontend:

    apt-get install ubiquity ubiquity-frontend-kde

Note that GTK frontend is also preferred for LXDE, XFCE, Fluxbox, Openbox, etc.

### I want my ISO to be very minimalistic, can you tell me some tips & tricks?
You can find some advice in ["Tips" page](https://github.com/fluxer/Customizer/wiki/Tips).

## Further Asked Questions
### What are the passwords for the user and root for the builded ISO?
Blank, none, zero, nada, niets. There is no password and you shouldn't be asked for root password when invoking `sudo`. If you can't login when booting the builded ISO then you've done something wrong. Try to use simple name for live user (i.e. "live" without the quotes) with US keyboard layout and rebuild it.
### Can I customize 64-bit (amd64/x86_64) ISO images from 32-bit (i386/x86) host OS?
No and yes. If you are using 32-bit host and trying to customize 64-bit ISO image, the script which extracts the ISO image will prevent you from doing so. But if you modify the scripts and remove the part which checks the system architecture, you can remove this restriction. Though, you can't chroot to install packages or anything major.
### Can I compile and install my own Kernel into the filesystem?
Yes. You must compile your kernel and build DEB package for it. Run Customizer, click "Install DEB" and select the `.deb` package. Also, you can purge unwanted kernels (invoke `apt-get purge linux-image* linux-headers*` in the chrooted Terminal) before installing your kernel. If you are new to compiling Kernel in Ubuntu, we suggest you to check [this guide] (https://help.ubuntu.com/community/Kernel/Compile).
### Can I build multiple ISO images to put them on 2, 3 or more CDs?
No. The squashed filesystem must be on a single CD or DVD with 4GB ISO image size limit. There are known workarounds, but Customizer cannot build multiple ISO images at present.

## Finally Asked Questions
### Can I translate Customizer to my foreign language?
Yes. Since I want a stable release and GUI isn't changing much, translations are welcomed. You can either: [1] include the link to translation files and submit as open issue [here](https://github.com/fluxer/Customizer/issues/new), [2] fork the repository by clicking [here](https://github.com/fluxer/Customizer/fork) or [3] send the translation files itself to `xakepa10@gmail.com`.
### I found an issue, how can I get support from the developers?
To report a bug, create and submit your issue on [this page] (https://github.com/fluxer/Customizer/issues). The developers will look into submitted issues from time to time, usually a day or two. Only issues found in latest versions of Customizer are concerned. Therefore, issues in older versions will be ignored.