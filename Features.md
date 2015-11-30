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
> [Other features](https://github.com/clearkimura/Customizer/wiki/Features#other-features)

### A. Main

#### 1. Select ISO

In Customizer GUI, select **Main** tab and click **Select ISO** button, then select an ISO image file that is supported. Click on **Open** button to extract the ISO image file and wait until Customizer GUI is ready. Else, edit line 19 in `/etc/customizer.conf` file using a text editor as root, save and close the file, then run `sudo customizer -e` in host Terminal.

#### 2. Configuration

In Customizer GUI, select **Main** tab and edit the text fields by changing the name to another name of choice. Use only lowercase characters (a-z) for best compatibility.

Click in the text field under **Live user** to change the username for the Live CD session. Else, edit line 5 in `$WORKDIR/FileSystem/etc/casper.conf` file using a text editor as root, then save and close the file.

Click in the text field under **Hostname** to change the hostname for the Live CD session. Else, edit line 7 in `$WORKDIR/FileSystem/etc/casper.conf` file using a text editor as root, then save and close the file.

#### 3. Customization

In Customizer GUI, select **Main** tab and click one button at a time to use the feature.

Click on **Edit sources** button to open `sources.list` file in a text editor as root. When making changes, the file must be saved then closed. Else, target file can be accessed manually at `$WORKDIR/FileSystem/etc/apt/sources.list` via host Terminal.

Click on **Terminal** button to open the chroot Terminal, which is automatically run as root. Else, run `sudo customizer -c` in the host Terminal. In fact, running `apt-get update` in the chroot Terminal will update database in the remix and *not* the host system.

Click on **Archive** button to run package manager found on ISO image, usually `synaptic`. Else, run `sudo customizer -p` in the host Terminal.

Click on **Desktop** button to run graphical Desktop in a X-nested session via Xephyr. Else, run `sudo customizer -x` in the host Terminal.

Click on **Install DEB** button to open a selection dialog window to choose target Debian package `.deb` file. Else, edit line 20 in `/etc/customizer.conf` file using a text editor, save and close the file, then run `sudo customizer -d` in the host Terminal.

Click on **Execute hook** button to open a selection dialog window to choose target script, such as `.sh` file. Else, edit line 21 in `/etc/customizer.conf` file using a text editor, save and close the file, then run `sudo customizer -k` in the host Terminal.

#### 4. Rebuild ISO

In Customizer GUI, select **Main** tab and click **Rebuild ISO** button to rebuild existing work into a new ISO image. Else, run `sudo customizer -r` in the host Terminal.

Any existing ISO image will be removed before a new one is created. The ISO image will be created at `$WORKDIR` as root. User can create a copy of the ISO image in other location for backup purpose.

#### 5. QEMU

In Customizer GUI, select **Main** tab and click **QEMU** button to test run the new ISO image in QEMU virtual machine. Else, run `sudo customizer -q` in the host Terminal.

#### 6. Clean

In Customizer GUI, select **Main** tab and click **Clean** button to delete existing work. Else, run `sudo customizer -t` in the host Terminal.

Anyway, this action will *not* delete the ISO image at `$WORKDIR`. User must delete the ISO image manually as root.

### B. Extra

#### 1. Browse FileSystem

In Customizer GUI, select **Extra** tab and click on **Browse FileSystem** button to open `FileSystem` directory in the file manager as root. Else, target directory can be accessed manually at `$WORKDIR/FileSystem` via host Terminal.

#### 2. Browse ISO

In Customizer GUI, select **Extra** tab and click on **Browse ISO** button to open `ISO` directory in the file manager as root. Else, target directory can be accessed manually at `$WORKDIR/ISO` via host Terminal.

### C. Settings

In Customizer GUI, select **Settings** tab to view or change the settings for the work directory, locales, X-nest resolution, QEMU RAM (in MB) and SquashFS compression format. Any changes made will be saved in `/etc/customizer.conf` file.

The working directory `$WORKDIR` refers to `/home` directory by default.

### Other features

Even Customizer GUI is closed, any unfinished work will remain intact as long as the **Select ISO** or **Clean** button is *not* clicked. Customizer allows the user to continue from last time the work has been left.

The faster way to replace current ISO image is to use **Select ISO** button directly. This is equivalent to the the orderly steps "click **Clean** button, wait, click **Select ISO** button".

While these features are sufficient, user may notice to some limitations while remastering (mainly due to chroot limitations). For such cases, workarounds and howtos may be found in [Tutorials](https://github.com/clearkimura/Customizer/wiki/Tutorials) page.