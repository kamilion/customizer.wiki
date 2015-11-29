**Some advice for creating minimalist ISO images. The official user guide included this topic back in 2012. Now this topic is part of the tutorials.**

> **Contents**
> 
> [List of advice](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#list-of-advice)
> 
> 1. [Don't install recommended packages](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#1-dont-install-recommended-packages)
> 2. [Purge unnecessary locales](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#2-purge-unnecessary-locales)
> 3. [Delete boot files before creating the filesystem.squashfs](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#3-delete-boot-files-before-creating-the-filesystemsquashfs)
> 4. [Install minimal X](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#4-install-minimal-x)
> 5. [Don't use full desktop environment](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#5-dont-use-full-desktop-environment)
> 6. [Install and run BleachBit](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#6-install-and-run-bleachbit)
> 7. [Install only native applications](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#7-install-only-native-applications)
> 8. [Forget about 'eye candy'](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#8-forget-about-eye-candy)
> 
> [Beyond this list](https://github.com/clearkimura/Customizer/wiki/Minimalist-ISO#beyond-this-list)

### List of advice

#### 1. Don't install recommended packages

Whenever using APT to install packages from Terminal, run the following.

```
apt-get install [package] --no-install-recommends
```

If you want APT to do this always *without* above command, type the following.

```
cat > /etc/apt/apt.conf << EOF
APT::Install-Recommends "false";
APT::Install-Suggests "false";
EOF
```

This will reduce the number of packages to be installed, thus less amount of disk space in use. However, some features might not work or missing.

#### 2. Purge unnecessary locales

Install the tool to purge unused locales and optional man-pages.

```
apt-get install localepurge dialog
```

You will be asked which locales to “keep and preserve” and few more questions. Then run the following to purge the rest.

```
localepurge
mandb
```

This will reduce at least 20 MB, up to 100 MB of disk usage. If you wish to limit number of supported languages, this is a convenient way to do.

#### 3. Delete boot files before creating the filesystem.squashfs

Unless you know what you are doing, this is *not* advisable at all.

This will reduce from 5 to 20 MB of disk space. However, deleting the boot files can do more harm than good. Read [this comment under issue #29](https://github.com/clearkimura/Customizer/issues/29#issuecomment-68189303), for example.

#### 4. Install minimal X

Don't install the Xorg meta package. Instead, you can choose to install minimal X using selective packages. To install minimal X-server, open Terminal and run the following.

```
apt-get install xserver-xorg xinit
```

This will reduce significant amount of disk space, but exact amount is not known. However, either input devices or video display may not function properly on your machine. You will have to figure out by own, which drivers are used for your machine.

#### 5. Don't use full desktop environment

Avoid GNOME, KDE, GNOME Shell or Unity in your remix. Full desktop environment (DE) and shell environment provides rich features but heavyweight. Therefore, consumes more disk space.

Quoted from [@fluxer](https://github.com/fluxer):

> I've stopped using those bloated DEs long ago, however if I have to choose a DE it will be XFCE - very minimalist, yet functional. If you know your way around, I would recommend Openbox or Fluxbox. Both are very good choices for Window Manager - lightweight and configurable.

Quoted from [@clearkimura](https://github.com/clearkimura):

> While working on my first remix, I found GNOME 2.x takes less than 67 MB disk space and 62 MB RAM at bare. Depending on package selection made, GNOME is not as bloated as the one in official releases.

This will reduce significant amount of disk space. But if you are already used to a full Desktop Environment, you might find many features are missing in lightweight counterparts.

#### 6. Install and run BleachBit

If you have enabled "universe" repository, install Bleachbit. It can delete locales, similar to `localepurge`, as well as more options to clean your system thoroughly, with select or deselect options.

```
apt-get install bleachbit
```

This will reduce at least 20 MB or more amount of disk space. However, using Bleachbit for building Live CD may pose problems, such as incorrect config rendering.

#### 7. Install only native applications

For example, you can install KDE applications in GNOME desktop environment. But this requires you to install KDE and Qt dependencies which are usually not used by applications in GNOME. Hence, this also applies to other cases below:

- Install only GTK applications in GNOME, Xfce, LXDE environment
- Install only Qt applications in KDE environment
- Avoid applications based on Java
- Avoid applications based on Mono

Unity is the default interface since Ubuntu 11.04 (Natty Narwhal). If you choose to install Unity as your desktop environment, you will most likely need both GTK and Qt dependencies. More recent Unity releases depend only on Qt.

This will reduce at least 20 MB for removing Mono; reduce more than 100 MB for removing Java. However, it can be difficult to decide whether to include popular but non-native applications or not.

#### 8. Forget about 'eye candy'

Eye candy is the pleasing feature that displays animations and effects. Notably, Compiz provides these features in some distribution releases. But these features are extravagant thus, only wastes extra disk space and increases resource consumption.

This will reduce some amount of disk space and also reduce resource consumptions. However, expect limited animations and effects in lightweight environments; No turning desktops and such.

### Beyond this list

While the listed advice are never exhausive, these are good places to start for most users. Ultimately, the key to creating minimalist ISO images is being selective.