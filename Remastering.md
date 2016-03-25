###### **Featured articles on this Wiki:** [Definition](https://github.com/clearkimura/Customizer/wiki/Definition) · [Rebranding](https://github.com/clearkimura/Customizer/wiki/Rebranding) · **↓ Remastering**

**Introduction to remastering software: Customizer is an advanced Live CD customization and remastering tool for building an Ubuntu-based remix.**

Remastering means to create a new version from the original [[1](#r1)][[2](#r2)]. In software development, this refers to recreating system software that includes applications and customizations while sharing the same codebase of the original [[3](#r3)].

Debian is one of the five distributions that changed Linux [[4](#r4)]. Debian has been remastered to create many Linux distributions, including Knoppix (2000) and Ubuntu (2004). The latter was also remastered to create Linux Mint (2006).

Klaus Knopper, the creator of Knoppix, is said to have made remastering popular [[3](#r3)][[5](#r5)] among users of GNU/Linux software. Knoppix was remastered as early as 2003 [[6](#r6)] to create Damn Small Linux, which had its first release in 2005 [[7](#r7)].

Knoppix has three options of customization (the easiest from top) [[8](#r8)]:

1. Load default image, then use cheat codes to specify parameters at boot prompt;
2. Install default image to external read/write media, with persistent memory and option 1;
3. Create new compressed image by remastering Knoppix itself

Following above, remastering is listed as third option and is the most difficult option. For typical users who are unfamiliar with chroot method, remastering seems to be a bad option. That was until Ubuntu Customization Kit debuted in 2006 [[9](#r9)].

[...]

The general workflow:

1. User installs and runs Customizer on a [supported host system](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems).
2. User selects a [supported ISO image](https://github.com/clearkimura/Customizer/wiki/Supported-images); Customizer extracts to the working directory.
3. After extract, Customizer checks features available on the ISO image.
4. User can do customization using [these features](https://github.com/clearkimura/Customizer/wiki/Features).
5. User rebuilds ISO, which Customizer compresses into a new ISO image.
6. User can test run this new ISO image in QEMU or any virtual machine.

Customizer is a convenient tool for remastering needs. On the contrary, the remastering process itself (step 4) depends on users' initiatives.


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

[**Back to top ↑**](https://github.com/clearkimura/Customizer/wiki/Remastering#featured-articles-on-this-wiki-definition--rebranding--remastering)