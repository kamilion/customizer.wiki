**Customizer includes useful features for remastering the ISO images. Users with some knowledge would find these features to be sufficient.**

> **Contents**
>
> A. [Main](https://github.com/clearkimura/Customizer/wiki/Features#a-extra)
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
> C. [Settings](https://github.com/clearkimura/Customizer/wiki/Features#c-extra)
> 
> [Other features](https://github.com/clearkimura/Customizer/wiki/Features#other-features)

### A. Main

#### 1. Select ISO

In the `Main` tab of Customizer GUI, it is the left-most button at bottom. Click this button to select a supported ISO image file. Upon selection, Customizer will begin to extract.

**Command-line method :** Edit line 19 in `/etc/customizer.conf` in a text editor as root, save and run `sudo customizer -e` in host Terminal.

#### 2. Configuration

In the `Main` tab of Customizer GUI, it is the two text fields at middle top. Edit text in these fields to name of choice.

##### 2.1 Live user

The username for the Live CD session.

**Command-line method :** Edit line 5 in `$WORKDIR/FileSystem/etc/casper.conf` in a text editor as root and save the file.

##### 2.2 Hostname

The hostname for the Live CD session.

**Command-line method :** Edit line 7 in `$WORKDIR/FileSystem/etc/casper.conf` in a text editor as root and save the file.

#### 3. Customization

In the `Main` tab of Customizer GUI, it is the six buttons arranged in middle bottom. Click either one button at a time to use respective features.

##### 3.1 Edit sources

This opens `$WORKDIR/FileSystem/etc/apt/sources.list` in a text editor, as root.

##### 3.2 Terminal

This opens the chroot Terminal.

**Command-line method :** Run `sudo customizer -c` in host Terminal.

##### 3.3 Archive

This runs package manager found on ISO image, usually `synaptic`.

**Command-line method :**  Run `sudo customizer -p` in host Terminal.

##### 3.4 Desktop

This runs graphical Desktop in a X-nested session via Xephyr.

**Command-line method :**  Run `sudo customizer -x` in host Terminal.

##### 3.5 Install DEB

This opens a selection dialog window to choose target Debian package `.deb` file.

**Command-line method :** Edit line 20 in `/etc/customizer.conf`, then run `sudo customizer -d` in host Terminal.

##### 3.6 Execute hook

This opens a selection dialog window to choose target script, such as `.sh` file.

**Command-line method :** Edit line 21 in `/etc/customizer.conf`, then run `sudo customizer -k` in host Terminal.

#### 4. Rebuild ISO

In the `Main` tab of Customizer GUI, it is the second button from left, at bottom. Click this button to rebuild existing work into a new ISO image, that will be created at `$WORKDIR`.

**Command-line method :** Run `sudo customizer -r` in host Terminal.

#### 5. QEMU

In the `Main` tab of Customizer GUI, it is the third button from left, at bottom. Click this button to test run the new ISO image in QEMU virtual machine.

**Command-line method :** Run `sudo customizer -q` in host Terminal.

#### 6. Clean

In the `Main` tab of Customizer GUI, it is the right-most button at bottom. Click this button to delete existing work. This will *not* delete the new ISO image at `$WORKDIR`.

**Command-line method :** Run `sudo customizer -t` in host Terminal.

### B. Extra

#### 1. Browse FileSystem

In Customizer GUI, select **Extra** tab and click on **Browse FileSystem** button to open `$WORKDIR/FileSystem` in the file manager as root. Else, target directory can be accessed manually via host Terminal.

#### 2. Browse ISO

In Customizer GUI, select **Extra** tab and click on **Browse ISO** button to open `$WORKDIR/ISO` in the file manager as root. Else, target directory can be accessed manually via host Terminal.

### C. Settings

In Customizer GUI, select **Settings** tab to view or change the settings for the work directory, locales, X-nest resolution, QEMU RAM (in MB) and SquashFS compression format. Any changes made will be saved in `/etc/customizer.conf` file.

The working directory `$WORKDIR` refers to `/home` directory by default.

### Other features

Even Customizer GUI is closed, any unfinished work will remain intact as long as the **Select ISO** or **Clean** button is *not* clicked. Customizer allows users to continue from last time the work has been left.

The faster way to replace current ISO image is to use **Select ISO** button directly. This is equivalent to the the orderly steps "click **Clean**, wait, click **Select ISO**".