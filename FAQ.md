## Frequently Asked Questions


### What can Customizer do?

It allows user to build an Ubuntu-based remix. To do this, Customizer needs a supported ISO image file to be extracted and rooted before user can start building. Then, user can customize the extracted image file, configure and rebuild into a new ISO image file.

Peek on features: Customizer can install desktop environment of choice, include [your own kernel] (https://help.ubuntu.com/community/Kernel/Compile), install standalone DEB and available packages from repository, change syslinux splash, Live CD user/host name, preview as Live session and more.

> See also: Full user guide > 4.1 Limitations

***
### How can I install and run Customizer?

Download the installation script and run as executable. Debian, Ubuntu and its variants, Linux Mint users are recommended to use the script. You can download and install Customizer using script, by executing below commands in the Terminal.

    wget https://github.com/downloads/fluxer/Customizer/install.sh
    chmod +x install.sh
    sudo ./install.sh -i

Or, Ubuntu users can choose to install via PPA.

    sudo add-apt-repository ppa:customizer-dev-team/stable/ubuntu
    sudo apt-get update
    sudo apt-get install customizer

Finally, run Customizer using the following command.

    sudo /opt/Customizer/GUI.gambas

> See also: Quick Guide 1 (How to install Customizer)

> See also: Full user guide > 2.2 Installing Customizer

***
### What ISO images are supported by Customizer?

The official Ubuntu and its derivatives' Live CD ISO images, of any releases, which has support at present. The smallest Ubuntu-based ISO image available for building your remix is [Ubuntu Mini Remix](http://www.ubuntu-mini-remix.org/).

Advanced users can also download [daily build and minimal tarballs](http://cdimage.ubuntu.com/) for upgrading to latest ISO image. Ensure that an ISO image has been loaded to Customizer before replacing existing build with a newer build found in tarball. 

#### Supported images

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

#### Unsupported images

* Minimal CD

   > Unlike Live CD that contains `squashfs` compressed image, the minimal image contains only packages needed for downloading most recent packages for installation. More details at [Installation/MinimalCD - Community Ubuntu Documentation](https://help.ubuntu.com/community/Installation/MinimalCD).

* Alternate install CD

    > Unlike Live CD that contains `squashfs` compressed image, the alternative image contains only installable DEB packages. To build your own CD that contains DEB packages, look into [APTonCD](http://aptoncd.sourceforge.net/). See also [Keyrx](http://keryxproject.org/) and [Sushi huh?](http://sushi-huh.sourceforge.net/).

* Debian releases

    > Both Debian and Ubuntu ISO images uses squashed filesystem. But Debian ISO image structure is different from Ubuntu, therefore unsupported. To build your own Debian based Live CDs, look into [live-build project](http://live.debian.net/) and [Debian Wiki](http://wiki.debian.org/LiveCD).

***
### How can I report a bug, submit an issue or translation?

Create and submit your issue [here](https://github.com/fluxer/Customizer/issues). 

#### Bug report

**IMPORTANT** You should include the following details: what version of system host, 
what version of customizer, what ISO image, description of problem, full output log that is not just the part of what you consider relevant, and if possible, relevant screenshots.

Example of a bug report:

    Ubuntu 12.04 host, Customizer 3.2.1, ubuntu-mini-remix-12.04-amd64. Using GUI, after select 'Build',
    cannot create ISO image file, Terminal shows Error 119: No kernel found when compiling image.

The developers will look into submitted issues from time to time, usually a day or two.
Only issues found in latest versions of Customizer are concerned. Issues in older versions will
be ignored. To check latest releases, visit the [changes log page](https://github.com/fluxer/Customizer/wiki/Changes-log).

> See also: Full user guide > 4.2 Known issues and fixes

#### Translation

Customizer is available in English by default. If you are a native user of other language and understand English as well, you are free to translate this application to your native language.

To submit your translation, you can either do one of the following:

* include the link to translation files and submit as open issue [here](https://github.com/fluxer/Customizer/issues/new) or,

* [fork](https://github.com/fluxer/Customizer/fork) the repository or,

* send the translation files itself to `xakepa10@gmail.com`

***
### What if I have an enquiry, I found missing information on wiki, etc?

You may submit your enquiry to `clearkimura@gmail.com` and/or `xakepa10@gmail.com`.