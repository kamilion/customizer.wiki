**Customizer includes useful features for remastering the ISO images. Users with some knowledge would find these features to be sufficient.**

> **Contents**
>
> A. [Main](https://github.com/clearkimura/Customizer/wiki/Features#a-main)
> 
> 1. [Select ISO](https://github.com/clearkimura/Customizer/wiki/Features#1-select-iso)
> 2. [Configuration](https://github.com/clearkimura/Customizer/wiki/Features#2-configuration)
> 3. [Customization](https://github.com/clearkimura/Customizer/wiki/Features#3-customization)
> 4. [Rebuild ISO](https://github.com/clearkimura/Customizer/wiki/Features#4-rebuild-iso)
> 5. [QEMU](https://github.com/clearkimura/Customizer/wiki/Features#5-qemu)
> 6. [Clean](https://github.com/clearkimura/Customizer/wiki/Features#6-clean)
> 
> B. [Extra](https://github.com/clearkimura/Customizer/wiki/Features#b-extra)
> 
> 1. [Browse FileSystem](https://github.com/clearkimura/Customizer/wiki/Features#1-browse-filesystem)
> 2. [Browse ISO](https://github.com/clearkimura/Customizer/wiki/Features#2-browse-iso)
> 
> C. [Settings](https://github.com/clearkimura/Customizer/wiki/Features#c-settings)
> 
> D. [Hidden features](https://github.com/clearkimura/Customizer/wiki/Features#d-hidden-features)
> 
> 1. [Exclude files](https://github.com/clearkimura/Customizer/wiki/Features#1-exclude-files)
> 2. [Continue from last time](https://github.com/clearkimura/Customizer/wiki/Features#2-continue-from-last-time)
> 3. [Select ISO faster](https://github.com/clearkimura/Customizer/wiki/Features#3-select-iso-faster)
> 
> E. [Limitations](https://github.com/clearkimura/Customizer/wiki/Features#e-limitations)

### A. Main

![](https://www.dropbox.com/s/50gw5qporckrezo/c411-gui-a.png?dl=1)

#### 1. Select ISO

In «Main» tab, click «Select ISO» button, choose an ISO image and click «Open» button to extract the image. Else, edit line 19 in `/etc/customizer.conf` in a text editor as root, save and close the file, then run `sudo customizer -e` in host Terminal. This may take a minute or more.

#### 2. Configuration

In «Main» tab, edit the text fields by changing the name to another name of choice.

* Live user: the username for the Live CD session (line 5)

* Hostname: the hostname for the Live CD session (line 7)

Else, edit the corresponding lines in `$WORKDIR/FileSystem/etc/casper.conf` file using a text editor as root, then save and close the file.

![](https://www.dropbox.com/s/wbrojfm1tjg4yhl/c411-nano-casper.png?dl=1)

Avoid spaces. Use only lowercase characters (a-z) for best compatibility.

#### 3. Customization

In «Main» tab, click one button at a time to use the feature.

* «Edit sources» button will open `sources.list` file in a text editor as root. When making changes, the file must be saved then closed. Else, target file can be accessed at `$WORKDIR/FileSystem/etc/apt/sources.list` via host Terminal.

* «Terminal» button will open the chroot Terminal. Else, run `sudo customizer -c` in the host Terminal.

* «Archive» button will run package manager found on ISO image, usually `synaptic`. Else, run `sudo customizer -p` in the host Terminal.

* «Desktop» button will run graphical Desktop in a X-nested session via Xephyr. Else, run `sudo customizer -x` in the host Terminal.

* «Install DEB» button will open a selection dialog window to choose target package (`*.deb`). Else, edit line 20 in `/etc/customizer.conf` file using a text editor, save and close the file, then run `sudo customizer -d` in the host Terminal.

* «Execute hook» button will open a selection dialog window to choose target script (`*.sh` or such). Else, edit line 21 in `/etc/customizer.conf` file using a text editor, save and close the file, then run `sudo customizer -k` in the host Terminal.

Running `apt-get update` in the chroot Terminal will update database in the remix and *not* the host system. When running chroot Terminal, user will see `:/#` instead of `:~$` in command prompt.

    * Chrooting...
      => Checking
      => Chrooting
    root@hostname:/# 

The «Archive» button will be enabled if package manager is installed. Similarly, «Desktop» button will be enabled if at least one X environment is installed.

#### 4. Rebuild ISO

In «Main» tab, click «Rebuild ISO» button to rebuild existing work into a new ISO image. Else, run `sudo customizer -r` in the host Terminal.

Any existing image will be removed, before a new one is created. The image will be created at `$WORKDIR` as root. User can create a copy of the image in other location for backup purpose.

Prior to rebuilding a new ISO image, user has additional option to exclude files ([See D.1.](https://github.com/clearkimura/Customizer/wiki/Features#1-exclude-files)).

#### 5. QEMU

In «Main» tab, click «QEMU» button to test run the new ISO image in QEMU virtual machine. Else, run `sudo customizer -q` in the host Terminal.

This action will run QEMU using virtual memory that is specified in «Settings» tab of Customizer. KVM is enabled automatically if the host machine supports virtualization.

QEMU will run mostly using default parameters, which is expected to always work. However, this also means QEMU might not be optimized for running a "decent" environment.

The «QEMU» button will be enabled, after a new ISO image has been created by «Rebuild ISO».

#### 6. Clean

In «Main» tab, click «Clean» button to delete existing work. Else, run `sudo customizer -t` in the host Terminal.

Anyway, this action will *not* delete the ISO image at `$WORKDIR`. User must manually delete the image as root.

### B. Extra

![](https://www.dropbox.com/s/i2vbhubdxy8cp14/c411-gui-b.png?dl=1)

#### 1. Browse FileSystem

In «Extra» tab, click «Browse FileSystem» button to open `FileSystem` directory in the file manager as root. Else, target directory can be accessed at `$WORKDIR/FileSystem` via host Terminal.

#### 2. Browse ISO

In «Extra» tab, click «Browse ISO» button to open `ISO` directory in the file manager as root. Else, target directory can be accessed at `$WORKDIR/ISO` via host Terminal.

### C. Settings

![](https://www.dropbox.com/s/umua9mcfcnoz5s8/c411-gui-c.png?dl=1)

In «Settings» tab, view or change the settings for the work directory, locales, X-nest resolution, QEMU RAM (in MB) and SquashFS compression format. Any changes made will be saved in `/etc/customizer.conf` file. Else, edit using a text editor from the host system.

![](https://www.dropbox.com/s/6001z6aaf62bwqt/c411-nano-conf.png?dl=1)

The working directory `$WORKDIR` refers to `/home` directory by default.

![](https://www.dropbox.com/s/7dvk1wd5fzdqbub/c411-gui-workdir.png?dl=1)

### D. Hidden features

#### 1. Exclude files

For additional option, edit `/usr/share/customizer/exclude.list` file. When user rebuilds ISO, Customizer will delete the files according to this listing.

![](https://www.dropbox.com/s/16em12vw2abovhi/c411-nano-exclude.png?dl=1)

#### 2. Continue from last time

Even Customizer GUI is closed, existing work will remain unchanged as long as «Clean» button is *not* clicked. The user can continue from last time immediately at next run.

#### 3. Select ISO faster

The faster way to replace current ISO image is to use «Select ISO» button directly. This is equivalent to these order of steps: click «Clean» button, wait, click «Select ISO» button.

### E. Limitations

Rebuilding a new ISO image must be less than 4 GB size, due to [limitation of ISO 9660 file system](https://en.wikipedia.org/wiki/ISO_9660#The_2.2F4_GiB_file_size_limit). Following this, it is the limitation of the compressed file `filesystem.squashfs` itself.

Also, user may notice at some limitations due to chroot limitations while remastering. For such cases, workarounds and howtos may be found in [Tutorials](https://github.com/clearkimura/Customizer/wiki/Tutorials) page.