## Frequently Asked Questions
### What Customizer can do?
It can build Ubuntu-based remix on top of existing ISO images. You can choose desktop enviroment of choice, [compile] (https://help.ubuntu.com/community/Kernel/Compile) and include your own kernel, install standalone DEB and available packages from repository and test your remix in Live session. Customizer can change syslinux splash, Live CD user/host name and more.

> See also '4.1 Limitations' in the full user guide

### How can I install Customizer?
Follow [this 3-step installation](https://docs.google.com/document/d/1MF-GZYX90E4JKHGtnAKK3LHFYVV3ArC641QFOr3lgNU/edit). From 3.0.7, Customizer can be installed using script. Debian, K/X/L/Ubuntu, Linux Mint, Arch Linux users are recommended to use the script. In addition, Ubuntu users can choose to install via PPA.

> See also '2.2 Installation method' in the full user guide

### What ISO images are supported by Customizer?
The official Ubuntu and its derivatives' Live CD ISO images, of any releases, which has support at present. The only non-Live CD and smallest Ubuntu-based ISO image available for building your remix is [Ubuntu Mini Remix](http://www.ubuntu-mini-remix.org/). Supported ISO images with their links are listed below.

* Ubuntu Mini Remix &nbsp;&nbsp;&nbsp;<http://www.ubuntu-mini-remix.org/download/>
* Ubuntu &nbsp;&nbsp;&nbsp;<http://www.ubuntu.com/download/ubuntu/download>
* Ubuntu DVD, Torrents &nbsp;&nbsp;&nbsp;<http://www.ubuntu.com/download/ubuntu/alternative-download>
* Kubuntu &nbsp;&nbsp;&nbsp;<http://www.kubuntu.org/getkubuntu/download>
* Xubuntu &nbsp;&nbsp;&nbsp;<http://www.xubuntu.org/getubuntu>
* Lubuntu &nbsp;&nbsp;&nbsp;<http://lubuntu.lafibre.info>
* Edubuntu &nbsp;&nbsp;&nbsp;<http://cdimage.ubuntu.com/edubuntu/releases/>
* Linux Mint &nbsp;&nbsp;&nbsp;<http://www.linuxmint.com/mirrors.php>
* Ultimate Edition &nbsp;&nbsp;&nbsp;<https://sourceforge.net/projects/ultimateedition/files/>
* Ubuntu Saner Defaults Remix &nbsp;&nbsp;&nbsp;<https://sourceforge.net/projects/ubuntu-sdr/files/>
* EasyPeasy &nbsp;&nbsp;&nbsp;<https://sourceforge.net/projects/ubuntu-eee/files/>
* Joli OS &nbsp;&nbsp;&nbsp;<http://www.jolicloud.com/jolios/download>

Alternative images are *not* supported. Live CD contains a compressed image called `squashfs` however, the alternative image contains only installable DEB packages. To build your own CD that contains DEB packages, look into [APTonCD](http://aptoncd.sourceforge.net/). See also [Keyrx](http://keryxproject.org/) and [Sushi huh?](http://sushi-huh.sourceforge.net/).

Debian releases are *not* supported. To build your own Debian based Live CDs, look into [live-build project](http://live.debian.net/) and [Debian Wiki](http://wiki.debian.org/LiveCD).

### How can I report a bug or submit an issue?

To report a bug, you should include the following details: what version of system host, 
what version of customizer, what ISO image, description of problem and screenshot, if possible.
The developers will look into submitted issues from time to time, usually a day or two.
Only issues found in latest versions of Customizer are concerned. Issues in older versions will
be ignored.

Example of issue submission details:

    Ubuntu 12.04, Customizer 3.2.1, ubuntu-mini-remix-12.04-amd64. Using GUI, after select 'Build',
    cannot create ISO image file, Terminal shows Error 119: No kernel found when compiling image.

Create and submit your issue [here](https://github.com/fluxer/Customizer/issues).

### How can I contact the developers to..?

To translate the application, you can either: [1] include the link to translation files and submit as open issue [here](https://github.com/fluxer/Customizer/issues/new), [2] fork the repository by clicking [here](https://github.com/fluxer/Customizer/fork) or [3] send the translation files itself to `xakepa10@gmail.com`.

To report missing information on wiki, user guides or other documentations (i.e. reviews and mentions on Customizer found on the Web), you can inform at `clearkimura@gmail.com`.