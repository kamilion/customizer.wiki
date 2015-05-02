#### Frequently Asked Questions

**This page may be updated from time to time. If you are looking for installation methods and supported host system and images, refer to the [first guide](https://github.com/clearkimura/Customizer/wiki/First-guide).**

> **Contents**
> 
> 1. [What can Customizer do actually?](https://github.com/clearkimura/Customizer/wiki/FAQ#1-what-can-customizer-do-actually)
> 2. [Who will use Customizer?](https://github.com/clearkimura/Customizer/wiki/FAQ#2-who-will-use-customizer)
> 3. [Where to ask help for remastering?](https://github.com/clearkimura/Customizer/wiki/FAQ#3-where-to-ask-help-for-remastering)
> 4. [There's no place for discussion, why?](https://github.com/clearkimura/Customizer/wiki/FAQ#4-theres-no-place-for-discussion-why)
> 5. [Customizer doesn't work for me, help!](https://github.com/clearkimura/Customizer/wiki/FAQ#5-customizer-doesnt-work-for-me-help)
> 
> [Do you have other questions?](https://github.com/clearkimura/Customizer/wiki/FAQ#do-you-have-other-questions)

#### 1. What can Customizer do actually?

Customizer can do anything that is doable within the chroot environment. That includes adding [your own kernel] (https://help.ubuntu.com/community/Kernel/Compile), packages and other customizations.

Remastering is not only using command line via Terminal, but also using graphical interface on Desktop via [Xephyr](http://en.wikipedia.org/wiki/Xephyr)--which lacked in [Ubuntu Customization Kit](http://sourceforge.net/projects/uck/).

One important feature that other remastering tools lacking, is the option to continue from where the users had left earlier without starting all over again. Customizer has this option.

#### 2. Who will use Customizer?

Customizer is suitable for users whom wanting to create Ubuntu-based remix for personal use. It is possible to create a distribution, provided branding is properly removed `[*]`.

It's appealing to users wanting to install applications which are not pre-installed on official ISO image, or to whom just want to experiment in building a remix.

`[*]` Note that Customizer does not support [full rebranding](https://github.com/clearkimura/Customizer/wiki/Rebranding) per se.

#### 3. Where to ask help for remastering?

Short answer is, nowhere. Because remastering is such a niche interest, the so-called "help" is often found as outdated Wiki pages or single post on random blog.

You may try to ask at [Ubuntu Forums](http://ubuntuforums.org/index.php), [Ask Ubuntu](http://askubuntu.com/), [Super User](http://superuser.com/) and other sites. Still, your question may be [rejected](http://superuser.com/questions/367219/how-to-use-ubiquity-command-when-booting-ubuntu-live-cd) or [getting vague answers](http://superuser.com/questions/144887/creating-a-custom-ubuntu-iso), which is unsurprising.

Prior to remastering, users are advised read the [First guide](https://github.com/clearkimura/Customizer/wiki/First-guide) and [Tutorials](https://github.com/clearkimura/Customizer/wiki/Tutorials) to get the basic idea. Also, look up known issues and changes between [Ubuntu releases](https://wiki.ubuntu.com/Releases).

#### 4. There's no place for discussion, why?

We had a forum, twice. First on Sourceforge.net (until late-2011), then organized by a contributor on Freeforums.org (early-2014). Not much activities, then had to be closed.

For now, we have only [GitHub Issues section](https://github.com/clearkimura/Customizer/issues) for bug reports and questions related to Customizer. You can submit your suggestion for discussion place too.

#### 5. Customizer doesn't work for me, help!

Blaming won't help and remastering isn't without problem. First of all, you should double-check your [working steps and environment](https://github.com/clearkimura/Customizer/wiki/First-guide).

Then for asking help, explain properly what didn't work for you and provide relevant details. Submit your issue by following [this guideline and steps](https://github.com/clearkimura/Customizer/wiki/Issue-submission).

#### Do you have other questions?

If you have questions that doesn't appear on this FAQ page, you can submit your question as [a new issue](https://github.com/clearkimura/Customizer/issues/new). Or, find out how you can [contribute](https://github.com/clearkimura/Customizer/wiki/Contribute).

`old faq begins`
***
#### What can Customizer do?

It allows user to build an Ubuntu-based remix. To do this, Customizer needs a supported ISO image file to be extracted and rooted before user can start building. Then, user can customize the extracted image file, configure and rebuild into a new ISO image file.

Peek on features: Customizer can install desktop environment of choice, include [your own kernel] (https://help.ubuntu.com/community/Kernel/Compile), install standalone DEB and available packages from repository, change Live CD user/host name, preview as Live session and more.

***
#### How can I report a bug, submit an issue or translation?

##### Bug report

To submit a bug report, read this [guideline](https://github.com/clearkimura/Customizer/wiki/Issue-submission) beforehand.

##### Translation

To submit your translation, you can either do one of the following:

* include the link to translation files and submit as open issue [here](https://github.com/fluxer/Customizer/issues/new) or,

* [fork](https://github.com/fluxer/Customizer/fork) the repository or,

* send the translation files itself to `xakepa10@gmail.com`

Customizer is available in English by default. If you are a native user of other language and understand English as well, you are free to translate this application to your native language.

***
#### How can I give feedback, or share my remastering experience using Customizer? Can I view the feedback results from other respondents?

You can submit [your feedback here](https://docs.google.com/forms/d/1ZKASLAHtW6QN3p9w-I-yEaaEUSl5fr6UOuHsMts8omc/viewform). Yes, you can view the results from the same link and choose "No, just view the results" option.

However, the respondents feedback details, such as optional nickname and "Others" text contents cannot be viewed by the Public due to some limitations.

If you have written a review on your blog, you can inform and provide us the permalink to your blog post. We will quote the link in the [Archive page](https://github.com/clearkimura/Customizer/wiki/Archive) of our GitHub Wiki and list it according to article creation date.

***
#### There is no place for discussion! Why we don't have any forum?

We had a forum, twice. First organized by Customizer Development Team on Sourceforge.net (last activity was late-2011, later entirely taken down), and another time was organized by a contributor at Freeforums.org (early-2014).

But at the end, the forum activity had lessen until there is almost no active participations from users therefore went hiatus forever. There is no point of having a place of discussion, when hardly anyone participates.

For now, the only place of discussion is [GitHub Issues section](https://github.com/clearkimura/Customizer/issues?state=open) which is limited to issue and bug submission on Customizer.

***
#### What if I have an enquiry, I found missing information on wiki, etc?

You may submit your enquiry to `clearkimura@gmail.com` and/or `xakepa10@gmail.com`.

***
`old faq ends`