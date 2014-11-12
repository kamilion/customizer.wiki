### Frequently Asked Questions

***
### What can Customizer do?

It allows user to build an Ubuntu-based remix. To do this, Customizer needs a supported ISO image file to be extracted and rooted before user can start building. Then, user can customize the extracted image file, configure and rebuild into a new ISO image file.

Peek on features: Customizer can install desktop environment of choice, include [your own kernel] (https://help.ubuntu.com/community/Kernel/Compile), install standalone DEB and available packages from repository, change syslinux splash, Live CD user/host name, preview as Live session and more.

***
### Which host system is supported by Customizer?

UNIX and UNIX-like (Linux, BSD) operating system.

Notably, Customizer has been tested well on the following host system:

* Ubuntu 10.04 (Lucid), 32-bit
* Ubuntu 12.04 (Precise), 32-bit
* Ubuntu 14.04 (Trusty), 32-bit

**NOTE** As 12.04 or newer, KDE-based distribution cannot run Customizer properly. See [issue #36](https://github.com/fluxer/Customizer/issues/36) for details.

***
### How can I install and run Customizer?

Download the installation script and run as executable. Debian, Ubuntu and its variants, Linux Mint users are recommended to use the script. You can download and install Customizer using script, by executing below commands in the Terminal.

    wget https://dl.dropboxusercontent.com/u/54183088/install.sh
    chmod +x install.sh
    sudo ./install.sh -i

For Ubuntu 12.10 or newer releases, users are recommended to install Gambas 3 port.

    wget https://dl.dropboxusercontent.com/u/54183088/install.sh
    chmod +x install.sh
    sudo ./install.sh -b gambas3 -i

Finally, run Customizer using the following command:

    gksu /opt/Customizer/GUI.gambas

**IMPORTANT** If you are using KDE, replace `gksu` with `kdesu` or `kdesudo`. If you are using recent releases of Ubuntu and its official derivatives i.e. 14.04 or newer, replace `gksu` with `sudo`.

***
### What ISO images are supported by Customizer?

The official Ubuntu and its derivatives' Live CD ISO images, of any releases, which has support at present. The smallest Ubuntu-based ISO image available for building your remix is [Ubuntu Mini Remix](http://www.ubuntu-mini-remix.org/).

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

In addition to ISO images above, advanced users can also download [daily build and minimal tarballs](http://cdimage.ubuntu.com/) for upgrading to latest ISO image. Ensure that an ISO image has been loaded to Customizer before replacing existing build with a newer build found in tarball.

As 14.04 or newer, some official ISO image files may not be properly supported. See [issue #61](https://github.com/clearkimura/Customizer/issues/61) for details.

Additionally, you may want to look into [issue #73](https://github.com/clearkimura/Customizer/issues/73) which explains about devel branch that has better support for recent releases of Ubuntu and its derivatives.

#### Unsupported images

* Minimal CD
* Alternate install CD
* Debian releases

Live CD contains `squashfs` compressed image. In contrast, the [minimal CD](https://help.ubuntu.com/community/Installation/MinimalCD) contains only packages needed for downloading most recent packages for installation. And--the alternative image contains only installable DEB packages. And--both Debian and Ubuntu ISO images uses squashed filesystem, but Debian ISO image structure is different from Ubuntu. Above all, these images are unsupported.

***
### How can I report a bug, submit an issue or translation?

#### Bug report

To submit a bug report, read this [issue #50](https://github.com/fluxer/Customizer/issues/50) beforehand.

#### Translation

To submit your translation, you can either do one of the following:

* include the link to translation files and submit as open issue [here](https://github.com/fluxer/Customizer/issues/new) or,

* [fork](https://github.com/fluxer/Customizer/fork) the repository or,

* send the translation files itself to `xakepa10@gmail.com`

Customizer is available in English by default. If you are a native user of other language and understand English as well, you are free to translate this application to your native language.

***
### How can I give feedback, or share my remastering experience using Customizer? Can I view the feedback results from other respondents?

You can submit your feedback [here](https://docs.google.com/forms/d/17MVZtiSSmR3G-Qqy7Mbg1UejiQLefwMcyzro0gjawI8/viewform).

Yes, the public can view the [results page](https://docs.google.com/forms/d/17MVZtiSSmR3G-Qqy7Mbg1UejiQLefwMcyzro0gjawI8/viewanalytics). However, the respondents feedback details, such as optional nickname and "Others" text contents cannot be viewed by the Public due to some limitations.

If you have written a review on your blog, you can inform and provide us the permalink to your blog post. We will quote the link in the [Archive page](https://github.com/clearkimura/Customizer/wiki/Archive) of our GitHub Wiki and list it according to article creation date.

***
### There is no place for discussion! Why we don't have any forum?

We had a forum, twice. First organized by Customizer Development Team on Sourceforge.net (last activity was late-2011, later entirely taken down), and another time was organized by a contributor at Freeforums.org (early-2014).

But at the end, the forum activity had lessen until there is almost no active participations from users therefore went hiatus forever. There is no point of having a place of discussion, when hardly anyone participates.

For now, the only place of discussion is [GitHub Issues section](https://github.com/clearkimura/Customizer/issues?state=open) which is limited to issue and bug submission on Customizer.

***
### What if I have an enquiry, I found missing information on wiki, etc?

You may submit your enquiry to `clearkimura@gmail.com` and/or `xakepa10@gmail.com`.

#### For more information, look into our [user guide](https://docs.google.com/document/d/1PfhHnSBjv-IDI7Yh5obhMGYCAV9Gw1NPEynU4GqKTsA/edit).