###### **Featured articles on this Wiki:** [Definition](https://github.com/clearkimura/Customizer/wiki/Definition) · **↓ Rebranding** · [Remastering](https://github.com/clearkimura/Customizer/wiki/Remastering)

**Quick guide to branding Ubuntu-based ISO images. User will have to do this by themselves, since Customizer doesn't support full rebranding per se.**

Branding is the process of giving an identity to a product [[1](#r1)] and promotion of the product [[2](#r2)], to create public awareness. When remastering Ubuntu-based ISO images for your personal or organization's internal use, rebranding is not needed at all.

**For impatient users**

Rebranding is not needed at all. Period.

**For curious users**

On the other hand, rebranding can be a necessity when the remastered ISO image will be distributed [[3](#r3)][[4](#r4)]. If rebranding issue is not handled properly, this may turn into a legal issue. One such case is Ubuntu EEE (now known as "Easy Peasy") [[5](#r5)][[6](#r6)][[7](#r7)].

Rebranding isn't easy and is a tedious process. While Ubuntu and its derivatives have established their own brand [[8](#r8)], their branding specifications were defined much earlier than that [[9](#r9)].

Rebranding is mostly undocumented and takes too much time that typical users shouldn't do it.

So you want to do rebranding. Then, you should know where are "Ubuntu" and its branding within the ISO image and replace them [[10](#r10)]. But be careful, because rebranding can prevent you from updating the packages [[11](#r11)].

The easiest thing to do is to edit `/etc/lsb-release` file, while remastering the ISO image. To which extent to modify the file however, depends on your intention [[12](#r12)].

So you want to skip rebranding. Anyway, [what you create is a 'remix'](https://github.com/clearkimura/Customizer/wiki/Definition).

**TL;DR** Using remix for own use, skip rebranding. If the remix will be distributed, need rebranding.

---
**References**

<a name="r1">[1]</a> Generic definition concluded from readings by [@clearkimura](https://github.com/clearkimura)

<a name="r2">[2]</a> [branding](https://en.wiktionary.org/wiki/branding) definition from Wiktionary.org.

<a name="r3">[3]</a> [Intellectual property rights policy](http://www.ubuntu.com/legal/terms-and-policies/intellectual-property-policy) on Ubuntu.com, published by Canonical Limited. The policy was last updated on 15 July 2015 (Last visited on 4 Feb 2016).

<a name="r4">[4]</a> [The Ubuntu trademark policy](https://lwn.net/Articles/232003/) on LWN.net, posted April 26, 2007 by corbet. Older text that were quoted from [3], in 2007.

<a name="r5">[5]</a> [Mail from Canonical](http://www.geteasypeasy.com/mail-from-canonical/) on EasyPeasy.com, published on 10 September 2008.

<a name="r6">[6]</a> [Rebranding Ubuntu Eee](http://www.geteasypeasy.com/update-re-branding-ubuntu-eee-2/) on EasyPeasy.com, published on 24 October 2008.

<a name="r7">[7]</a> [Ubuntu Eee's new name!](http://www.geteasypeasy.com/ubuntu-eees-new-name/) on EasyPeasy.com, published on 15 December 2008.

<a name="r8">[8]</a> [Brand](https://wiki.ubuntu.com/Brand) on Ubuntu Wiki, last edited 2011-05-12 01:19:34.

<a name="r9">[9]</a> [DerivativeTeam/UDSNotes/UDU/Branding](https://wiki.ubuntu.com/DerivativeTeam/UDSNotes/UDU/Branding) on Ubuntu Wiki, last edited 2008-08-06 17:00:18.

<a name="r10">[10]</a> [Where do I need to change “Ubuntu” when naming my own custom distribution?](http://askubuntu.com/q/83521) on Ask Ubuntu, asked Nov 28 '11 at 20:08.

<a name="r11">[11]</a> [Why does my Linux version name read Linaro instead of Xubuntu and how can I fix it?](http://askubuntu.com/q/321161) on Ask Ubuntu, asked Jul 17 '13 at 15:14.

<a name="r12">[12]</a> [Custom Distro Trademark usage](http://askubuntu.com/q/682140) on Ask Ubuntu, asked Oct 6 '15 at 12:51.

[**Back to top ↑**](https://github.com/clearkimura/Customizer/wiki/Rebranding#featured-articles-on-this-wiki-definition---rebranding--remastering)