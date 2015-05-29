**Summary of core features in Customizer: Select ISO, Configuration, Customization, Rebuild ISO, QEMU, Clean.**

> **Contents**
> 
> Core features
>
> 1. Select ISO
> 2. Configuration
> 3. Customization
> 4. Rebuild ISO
> 5. QEMU
> 6. Clean

### Core features

#### 1. Select ISO

In the `Main` tab of Customizer GUI, it is the left-most button at bottom. Click this button to select a supported ISO image file. Upon selection, Customizer will begin to extract.

**Command-line method** Edit line 19 in `/etc/customizer.conf` in a text editor as root, save and run `sudo customizer -e` in host Terminal.

#### 2. Configuration

In the `Main` tab of Customizer GUI, it is the two text fields at middle top. Edit text in these fields to name of choice.

* **Live user** The username for the Live CD session.

* **Hostname** The hostname for the Live CD session.

**Command-line method** Edit line 5 and 7 in `$WORKDIR/FileSystem/etc/casper.conf` in a text editor as root and save the file.

#### 3. Customization

* **Edit sources**

* **Terminal**

* **Archive**

* **Desktop**

* **Install DEB**

* **Execute hook**

#### 4. Rebuild ISO

#### 5. QEMU

#### 6. Clean

TODO: Supporting text for first guide, explaining core features. Assigned to myself, @clearkimura.