###### **Featured articles on this Wiki:** [Definition](https://github.com/clearkimura/Customizer/wiki/Definition) · [Rebranding](https://github.com/clearkimura/Customizer/wiki/Rebranding) · **↓ Remastering**

**Introduction to remastering and remastering software. Meet Customizer, the advanced Live CD customization and remastering tool for building an Ubuntu-based remix.**

Remastering means to create a new version from the original [[1](#r1)][[2](#r2)]. In software development, this refers to recreating system software that includes applications and customizations while sharing the same codebase of the original [[3](#r3)].

Debian is one of the five distributions that changed Linux [[4](#r4)]. Debian has been remastered to create many Linux distributions, including Knoppix (2000) and Ubuntu (2004). The latter was also remastered to create Linux Mint (2006).

Klaus Knopper, the creator of Knoppix, is said to have made remastering popular [[3](#r3)][[5](#r5)] among users of GNU/Linux software. Knoppix was remastered as early as 2003 [[6](#r6)] to create Damn Small Linux, which had its first release in 2005 [[7](#r7)].

**The most difficult option**

Knoppix has three options of customization (the easiest from top) [[8](#r8)]:

1. Load default image, then use cheat codes to specify parameters at boot prompt;
2. Install default image to external read/write media, with persistent memory and option 1;
3. Create new compressed image by remastering Knoppix itself

Following above, remastering is listed as third option and is the most difficult option. For typical users who are unfamiliar with chroot method, remastering seems to be a bad option. That was until Ubuntu Customization Kit (UCK) debuted in 2006 [[9](#r9)][[10](#r10)].

With UCK, adding language support can be fully done via graphical user interface [[11](#r11)]. However, when remastering using the alternate CD [[12](#r12)] or Ubuntu Mini Remix ISO image [[13](#r13)], users are required to use `uck-remaster-*` scripts i.e. command line method.

Besides UCK, other notable remastering tools available for Ubuntu are Remastersys [[13](#r13)] and Novo Builder [[15](#r15)][[16](#r16)]. While these tools have been working well, either one always lack something that user needs. Following these, Novo Builder was forked to create Customizer [[17](#r17)].

**Remastering made easier**

Customizer takes a different approach to do remastering, by extracting the content of ISO image and splits into `/FileSystem` and `/ISO` directories. As a result, user can modify the files at anytime, rebuild, test, modify and test again [[17](#r17)].

The general workflow is described below.

1. User runs Customizer and selects a supported ISO image;
2. The contents are extracted in the working directory;
3. Customizer enables its features based on the selected ISO image;
4. User can customize from package manager (if available), chroot Terminal or hook;
5. User can rebuild a new ISO image at anytime;
6. User can test the new ISO image in QEMU or any virtual machine.

For a simple customization i.e. installing an additional package, it can be fully done via graphical user interface and takes just few clicks to remaster the ISO image from start to finish. The minimal interface makes simple for user to navigate and almost intuitive.

For advanced customizations, use the chroot Terminal or the hook to automate the process. It takes just a single click to open the chroot Terminal. This is much easier than command line method, which requires a single line of command (via UCK) or multiple steps (via chroot) [[18](#r18)].

**TL;DR** Remastering is the most difficult option for customization. Customizer makes things easier for the users to create an Ubuntu-based remix.

---
**References**

<a name="r1">[1]</a> [remastering](https://en.wiktionary.org/wiki/remastering) on Wiktionary, a Wiki-based Open Content dictionary.

<a name="r2">[2]</a> [remaster](http://www.pcmag.com/encyclopedia/term/59582/remaster) Definition from PC Magazine Encyclopedia.

<a name="r3">[3]</a> [Software remastering](https://en.wikipedia.org/wiki/Software_remastering) on Wikipedia, the free encyclopedia.

<a name="r4">[4]</a> [The Five Distros That Changed Linux](http://www.linux-mag.com/id/7651/) on Linux Magazine, published on December 16th, 2009.

<a name="r5">[5]</a> [knoppix-reloaded-2004-screen.pdf](http://www.knopper.net/knoppix-info/knoppix-reloaded-2004-screen.pdf), 17-page presentation slides titled KNOPPIX RELOADED – Remastering des Live-Systems by Klaus Knopper, Stand: 11.02.2004.

<a name="r6">[6]</a> [Index of /damnsmall/archive/](http://distro.ibiblio.org/damnsmall/archive/) on ibiblio, The Public's Library and Digital Archive. Note: The oldest version found is `damnsmall-0.4.8.iso` dated 2003-Sep-20.

<a name="r7">[7]</a> [Damn Small Linux](http://distrowatch.com/table.php?distribution=damnsmall) on DistroWatch.com. Note: First release noted is 1.01 dated 2005-04-15.

<a name="r8">[8]</a> [Customizing FAQ](http://knoppix.net/wiki/Customizing_FAQ) on Knoppix Documentation Wiki.

<a name="r9">[9]</a> [Ubuntu Customization Kit](https://launchpad.net/uck) on Launchpad.net, registered 2006-05-31.

<a name="r10">[10]</a> [Linux Experiment : Ubuntu Customization Kit](https://ardhian.wordpress.com/2006/07/18/linux-experiment-ubuntu-customization-kit/), the oldest review with screenshots of UCK 1.1, dated 2006-07-18 (lang:id).

<a name="r11">[11]</a> [Building Customized Ubuntu Live-CDs With UCK On Ubuntu 9.04](https://www.howtoforge.com/building-customized-ubuntu-live-cds-with-uck-on-ubuntu-9.04), the step by step to change the language of the Live-CD to German, on Howtoforge Linux Tutorials site.

<a name="r12">[12]</a> [Remastering an “Ubuntu alternate” ISO with Ubuntu Customization Kit – the complete guide](http://fabrizioballiano.net/2007/11/27/remastering-an-ubuntu-alternate-iso-with-ubuntu-customization-kit-the-complete-guide/), posted by Fabrizio Balliano, on November 27, 2007.

<a name="r13">[13]</a> [FAQ #1221](https://answers.launchpad.net/uck/+faq/1221), "uck-gui and Ubuntu Mini Remix" on Launchpad.net, dated 2010-07-28.

<a name="r14">[14]</a> [Remastersys Backup](https://web.archive.org/web/20100816180525/http://www.remastersys.com/), the legacy homepage via Internet Archive Wayback Machine, dated 2010-08-16.

<a name="r15">[15]</a> [Novo Builder](http://www.cyvoc.net/novoweb/), the official homepage since 2010.

<a name="r16">[16]</a> [make your own Custom LiveCD/distro easily Using Novo Builder](http://www.omgubuntu.co.uk/2010/06/make-your-own-custom-livecddistro-easily-using-novo-builder), the earliest review on OMG! Ubuntu! dated June 27, 2010.

<a name="r17">[17]</a> [Customizer User Guide 3.x](https://github.com/clearkimura/Customizer/wiki/Manuals#user-guide-3x), see page 12-13.

<a name="r18">[18]</a> [DebootstrapChroot](https://help.ubuntu.com/community/DebootstrapChroot) on Community Help Wiki.

[**Back to top ↑**](https://github.com/clearkimura/Customizer/wiki/Remastering#featured-articles-on-this-wiki-definition--rebranding---remastering)