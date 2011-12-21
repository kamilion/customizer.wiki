## Tips for creating minimalistic ISO image
There are lots of guide and how-to for you to read but here are our tricks:

### 1. Don't install recommended packages
Usually, the package manager will install recommended packages which consume additional disk space and packages you will probably never use. This is the default behaviour of APT. To avoid this, you can specify option in APT command as follow:

    apt-get install [package] --no-install-recommends

But if you want APT to do this always without above command, type the following in Terminal:

    cat > /etc/apt/apt.conf << EOF
    APT::Install-Recommends "false";
    APT::Install-Suggests "false";
    EOF

In Customizer, this option is found under `Extras > Tweaks` menu. To permanently disable the default APT behaviour, you need to untick the option "Install APT recommends/suggested".

### 2. Purge unnecessary locales
Some packages provide translation files to support languages other than English. But most users will only use one language at a time on their machine. As such, unused translation files wastes some disk space. To recover this disk space, there is a tool which will purge all locales (translation files) and optional man-pages. To install this tool, type the following in Terminal:

    apt-get install localepurge dialog

You will be asked which locales you want to PRESERVE and few more questions. Then issue the following to purge the rest:

    localepurge
    mandb

This may save at least 20MB on clean system and up to 100MB on system with a lot of packages.

### 3. Delete boot files before creating the filesystem.squashfs
In Customizer, this option is found under `Main > Settings` menu. If this option is checked, it will delete the created Kernel images (`/boot/initrd.img-*`, ~20MB) and the virtual RAM files (`/boot/vmlinuz-*`, ~ 5MB) which will save some space in final ISO image.

### 4. Install minimal X
Don't install the Xorg meta package. Instead, you can choose to install minimal X using selective packages. To install minimal X-server, type the following in Terminal:

    apt-get install xserver-xorg xinit

### 5. Don't use full desktop environment
Avoid GNOME, KDE, Gnome Shell or Unity in your remix. Full desktop environment (DE) and shell environment provides rich features but heavyweight. Therefore, consumes more disk space.

smil3y says,

> I've stopped using those bloated DE long ago, however if I have to choose a DE it will be XFCE - very minimalist, yet functional. If you know your way around, I would recommend Openbox or Fluxbox. Both are very good choices for Window Manager - lightweight, functional and configurable.

clearkimura says,

> While working on my first remix, I found that GNOME 2.x actually uses only 62MB at bare. Even with official light themes, it uses only 69MB. Depending on package selection made, GNOME is not as bloated as you find in official releases. Although, XFCE [has been reported](http://kmandla.wordpress.com/2010/12/02/also-not-a-joke-xfce-on-39mb/) able to run as low as 39MB RAM. I still use full desktop environment, but never use its full featured packages.

### 6. Install and run BleachBit
If you have enabled "universe" repository, we recommend you to install bleachbit.

    apt-get install bleachbit

This program can delete locales, which is similar to localepurge. But bleachbit provides more options to clean your system thoroughly, effectively removing `thumbs.db` files, backup files (`.bak`,`~`), old logs (`.log`) and leftover files from last installation you made. You can select or deselect options provided in this tool. This can recover disk space at least 20MB or more, depends on how much you have messed your system.

### 7. Install only native applications, if possible
For example, you can install KDE applications in GNOME desktop environment. But this requires you to install Qt-dependencies which is usually not used by applications in GNOME. Consequently you lose disk space owing to dependencies which GNOME applications will never use. In short, don't install applications which requires dependencies other than your desktop environment needs. Hence, the following advice:

* Install only GTK applications in GNOME, Xfce, LXDE environment
* Install only Qt applications in KDE environment
* Avoid applications based on Java (saves you more than 100MB disk space)
* Avoid applications based on Mono (saves you at least 20MB disk space)

Unity has been introduced as the default GUI since Ubuntu 11.04 (Natty Narwhal). If you choose to install Unity as your desktop environment, you will most likely need both GTK and Qt dependencies.

### 8. Forget about 'eye candy'
Eye candy is the pleasing feature that displays animations and effects. This includes application switching, workspaces preview, window behaviour and more. Compiz provides these features in official Ubuntu release, in addition to full desktop environment. But eye candy provides extravagant features which are not needed for most features to work. This not only wastes extra disk space, but also increase resource consumption.

### 9. Be wise and selective
This is the ultimate advice to conclude our tips.
