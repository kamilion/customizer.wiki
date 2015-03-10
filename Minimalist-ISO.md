#### Some advice for creating minimalist ISO images.

Our user guide included this topic back in 2012. Later, these were removed from there because it was somewhat strange to include generic help whilst the user guide is mainly written for Customizer. Now this topic is back, as part of our tutorial contents.

####1. Don't install recommended packages

* Run the following command when using APT to install packages:

        apt-get install [package] --no-install-recommends

* If you want APT to do this always *without* above command, type the following in Terminal:

        cat > /etc/apt/apt.conf << EOF
        APT::Install-Recommends "false";
        APT::Install-Suggests "false";
        EOF

* In Customizer, this option is found under  Extras > Tweaks  menu. To permanently disable the default APT behaviour, you need to untick the option "Install APT recommends/suggested".

####2. Purge unnecessary locales

* Install the tool to purge unused locales and optional man-pages:

        apt-get install localepurge dialog

* You will be asked which locales you want to “keep and preserve” and few more questions. Then issue the following to purge the rest:

        localepurge
        mandb

####3. Delete boot files before creating the filesystem.squashfs

* In Customizer, this option is found under  Main > Settings  menu. If this option is checked, it will delete the created Kernel images  /boot/initrd.img-*  and the virtual RAM files  /boot/vmlinuz-*.

####4. Install minimal X

* Don't install the Xorg meta package. Instead, you can choose to install minimal X using selective packages. To install minimal X-server, type the following in Terminal:

        apt-get install xserver-xorg xinit

####5. Don't use full desktop environment

* Avoid GNOME, KDE, Gnome Shell or Unity in your remix. Full desktop environment (DE) and shell environment provides rich features but heavyweight. Therefore, consumes more disk space.

* Quoted from @fluxer

   > I've stopped using those bloated DEs long ago, however if I have to choose a DE it will be XFCE - very minimalist, yet functional. If you know your way around, I would recommend Openbox or Fluxbox. Both are very good choices for Window Manager - lightweight and configurable.

* Quoted from @clearkimura

   > While working on my first remix, I found GNOME 2.x takes less than 67MB disk space and 62MB RAM at bare. Depending on package selection made, GNOME is not as bloated as the one in official releases.

####6. Install and run BleachBit

* If you have enabled "universe" repository, we recommend you to install bleachbit.

        apt-get install bleachbit

* This program can delete locales, which is similar to localepurge. But bleachbit provides more options to clean your system thoroughly, can select or deselect options.

* Warning for using Bleachbit for building Live CD; may pose issues like incorrect config rendering.

####7. Install only native applications

* For example, you can install KDE applications in GNOME desktop environment. But this requires you to install Qt-dependencies which is usually not used by applications in GNOME. Hence, this also applies to other cases below:

   - Install only GTK applications in GNOME, Xfce, LXDE environment
   - Install only Qt applications in KDE environment
   - Avoid applications based on Java
   - Avoid applications based on Mono

* Unity has been introduced as the default GUI since Ubuntu 11.04 (Natty Narwhal). If you choose to install Unity as your desktop environment, you will most likely need both GTK and Qt dependencies. More recent Unity releases depends only on Qt.

####8. Forget about 'eye candy'

* Eye candy is the pleasing feature that displays animations and effects. Notably, compiz provides these features in some distribution releases. But these features are extravagant thus, only wastes extra disk space and increase resource consumption.
