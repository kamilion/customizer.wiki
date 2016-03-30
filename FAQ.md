**This page may be updated from time to time. If you are looking for place to get started, refer to the [first guide](https://github.com/clearkimura/Customizer/wiki/First-guide). Else, continue reading to learn more.**

> **Contents**
> 
> A. [Frequently asked questions](https://github.com/clearkimura/Customizer/wiki/FAQ#a-frequently-asked-questions)
> 
> 1. [What can Customizer do actually?](https://github.com/clearkimura/Customizer/wiki/FAQ#1-what-can-customizer-do-actually)
> 2. [Who will use Customizer?](https://github.com/clearkimura/Customizer/wiki/FAQ#2-who-will-use-customizer)
> 3. [Where to ask help for remastering?](https://github.com/clearkimura/Customizer/wiki/FAQ#3-where-to-ask-help-for-remastering)
> 4. [There's no place for discussion, why?](https://github.com/clearkimura/Customizer/wiki/FAQ#4-theres-no-place-for-discussion-why)
> 5. [Customizer doesn't work for me, why?](https://github.com/clearkimura/Customizer/wiki/FAQ#5-customizer-doesnt-work-for-me-why)
> 6. [First guide doesn't work for me, why?](https://github.com/clearkimura/Customizer/wiki/FAQ#6-first-guide-doesnt-work-for-me-why)
> 7. [Can you help me do remastering?](https://github.com/clearkimura/Customizer/wiki/FAQ#7-can-you-help-me-do-remastering)
> 
> B. [Likely asked questions](https://github.com/clearkimura/Customizer/wiki/FAQ#b-likely-asked-questions)
> 
> 1. [What are the minimum requirements?](https://github.com/clearkimura/Customizer/wiki/FAQ#1-what-are-the-minimum-requirements)
> 2. [What are compatible distros and releases?](https://github.com/clearkimura/Customizer/wiki/FAQ#2-what-are-compatible-distros-and-releases)
> 3. [How about distro with EFI support?](https://github.com/clearkimura/Customizer/wiki/FAQ#3-how-about-distro-with-efi-support)
> 4. [Does "old stable" still work?](https://github.com/clearkimura/Customizer/wiki/FAQ#4-does-old-stable-still-work)
> 
> [Do you have other questions?](https://github.com/clearkimura/Customizer/wiki/FAQ#do-you-have-other-questions)

### A. Frequently asked questions

#### 1. What can Customizer do actually?

Customizer can do anything that is doable within the [chroot environment](https://help.ubuntu.com/community/DebootstrapChroot) i.e. adding [your own kernel] (https://help.ubuntu.com/community/Kernel/Compile), install packages, et cetera. It is possible to do from command line via Terminal and graphical interface via [Xephyr](http://en.wikipedia.org/wiki/Xephyr). See also [summary of features and limitations](https://github.com/clearkimura/Customizer/wiki/Features).

#### 2. Who will use Customizer?

Customizer is for users who want to create Ubuntu-based remix for personal use. To create a distribution, [branding](https://github.com/clearkimura/Customizer/wiki/Rebranding) shall be removed by themselves. Even to whom just want to experiment in building a remix, Customizer will make things easier than [doing from scratch](https://help.ubuntu.com/community/LiveCDCustomizationFromScratch).

#### 3. Where to ask help for remastering?

Short answer is, nowhere. Because remastering is such a niche interest, the so-called "help" is often found as outdated Wiki pages or single post on some blogs. Try asking at [Ubuntu Forums](http://ubuntuforums.org/index.php), [Ask Ubuntu](http://askubuntu.com/) or [Unix & Linux Stack Exchange](http://unix.stackexchange.com/). Note: Don't do cross-posting.

#### 4. There's no place for discussion, why?

We had a forum, twice, on Sourceforge.net until late-2011 and Freeforums.org until early-2014. The latter was organized by a contributor. Not much activities, then closed. Nowadays, [GitHub Issues](https://github.com/clearkimura/Customizer/issues) handles bug reports, questions and suggestions related to Customizer.

#### 5. Customizer doesn't work for me, why?

Remastering isn't without problem. Check your working steps in the [first guide](https://github.com/clearkimura/Customizer/wiki/First-guide) and check any [common mistakes](https://github.com/clearkimura/Customizer/wiki/Common-mistakes). When asking help, follow [this guideline](https://github.com/clearkimura/Customizer/wiki/Issue-submission) and create a [new issue](https://github.com/clearkimura/Customizer/issues/new).

#### 6. First guide doesn't work for me, why?

The guide works for ["old stable" from master branch](https://github.com/clearkimura/Customizer), which has been tested on [12.04](https://wiki.ubuntu.com/PrecisePangolin/ReleaseNotes) and [14.04](https://wiki.ubuntu.com/TrustyTahr/ReleaseNotes) releases. In other cases, user may need to install [non-meta packages](https://github.com/clearkimura/Customizer/wiki/Installation#minimal-dependencies) or even [modify `Makefile`](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems#host-system-compatibility) for non-Ubuntu systems. See also [entry B.4](https://github.com/clearkimura/Customizer/wiki/FAQ#4-does-old-stable-still-work).

#### 7. Can you help me do remastering?

While [remastering](https://github.com/clearkimura/Customizer/wiki/Remastering) is easier than [Linux From Scratch](http://www.linuxfromscratch.org/), it is still the most difficult option of customization. Depending on what you intend to achieve, remastering might not be for you. This is a demanding question, so you might not find any help without much reading.

### B. Likely asked questions

#### 1. What are the minimum requirements?

The requirements for running and using Customizer as follows.
* Intel Celeron 1.5 GHz or better
* 512 MB RAM or more
* free disk space is at least twice the size of ISO file to be remastered
* [Unix and Unix-like](http://superuser.com/q/48751) operating systems, which are [supported host systems](https://github.com/clearkimura/Customizer/wiki/Supported-host-systems)

#### 2. What are compatible distros and releases?

Any Ubuntu-based, Live CD ISO images are [supported images](https://github.com/clearkimura/Customizer/wiki/Supported-images). The smallest supported image is Ubuntu Mini Remix. For known issues in recent releases of Ubuntu ISO image, see [issue #76](https://github.com/clearkimura/Customizer/issues/76).

#### 3. How about distro with EFI support?

Remastering ISO images with EFI support seems to be rarely discussed here. The only clue we have is [issue #99](https://github.com/clearkimura/Customizer/issues/99).

#### 4. Does "old stable" still work?

Yes. The "old stable" release works well with 14.04 release and shall remain relevant, [as long as Python 2.7 series](http://legacy.python.org/dev/peps/pep-0394/#abstract) or [Python 2 on Ubuntu](https://wiki.ubuntu.com/Python) are available. Eventually, Customizer from [the forked repo](https://github.com/kamilion/customizer) will have better support for newer releases of Ubuntu.

### Do you have other questions?

If you have questions that doesn't appear on this FAQ page, you can either submit your question as [a new issue](https://github.com/clearkimura/Customizer/issues/new) or contact the development team members [in the contributors list](https://raw.githubusercontent.com/clearkimura/Customizer/master/Contributors). Else, find out how you can [contribute](https://github.com/clearkimura/Customizer/wiki/Contribute).