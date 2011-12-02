## Tips for creating minimalistic ISO image
There are a lot of guides and how-to which will provide you with a lot of useful information but here are my tricks for achieving very minimalistic Desktop:
### 1 .. Don't install recommended packages
This is available as an disable/enable option in "Tweaks". Usually when APT/Aptitude installs packges it will install also recommended packages which are lost of lot (and I mean A LOT) disk space and probably packages you will never use. So, how do I do that? Just tell APT not to install them this way:

    apt-get install some_package --no-install-recommends

If you want APT to do that always and not type it evertime you install a package then issue the following in "Terminal":

    cat > /etc/apt/apt.conf << EOF
    APT::Install-Recommends "false";
    APT::Install-Suggests "false";
    EOF

### 2 .. Purge the unnecessary locales
There is a tool which will purge all of the locales (translatation files) and man-pages optional which you probably don't need. Just install it:

    apt-get install localepurge dialog
You will be asked which locales you want to PRESERVE, the rest will be deleted and a few more questions. Then issue the following to purge them:

    localepurge
    mandb

This may save between 20MB (on clean system) and 100MB (on system with a lot of packages), pretty good,huh?

### 3 .. Delete boot files (initrd.img and vmlinuz) before creating the filesystem.squashfs
This option is available in Customizers "Settings". It will delete the created Kernel images (/boot/initrd.img-*, ~20MB in size) and the virtual RAM files (/boot/vmlinuz-*, ~ 5MB in size) which also saves space in the final ISO image.

### 4 .. Install minimal X
Don't install the Xorg meta package, to install minimal X-server issue this in "Terminal":

    apt-get install xserver-xorg xinit

### 5 .. Don't use full DE and forget about the "eye candy"
I've stopped using those bloated DEs long ago, however IF I have to choose a DE it will be XFCE - very minimalistic, yet functional. My recommendations are to go for Openbox or Fluxbox, they are both very good choices for Window Manager - lightweight, functinal and easy to configure (if you know your way around).

NOTE (M): GNOME and KDE are full desktop environment (DE). XFCE and LXDE are lightweight desktop environment for low-end machines. See Wikipedia for comparison between available DE on Linux: <http://en.wikipedia.org/wiki/Comparison_of_X_Window_System_desktop_environments>

### And two more suggestions from clearkimura:

### 6 .. Install and run BleachBit
If you have enabled "universe" repository, you can install bleachbit.

    apt-get install bleachbit

This program can delete locales, which is similar to localepurge. But bleachbit provides more options to clean your system thoroughly, effectively removing thumbs.db files, backup files (~scraps.txt), old logs and leftover files from last installation you made. You can select/deselect options provided in this tool. This can recover disk space at least 20MB or more, depends on how much you have messed your system.

### 7 .. Install only native applications, if possible

For example, you can install KDE applications in GNOME desktop environment. But this requires you to install Qt-dependencies which is usually not used by applications in GNOME. Consequently you lose disk space owing to dependencies which GNOME applications will never use. In short, don't install applications which requires dependencies other than your desktop environment needs. Hence, the following advice:

* Install only GTK applications in GNOME, Xfce, LXDE environment
* Install only Qt applications in KDE environment
* Avoid applications based on Java (saves you more than 100MB disk space)
* Avoid applications based on Mono (saves you at least 20MB disk space)