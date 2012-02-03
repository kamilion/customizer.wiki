## Before installation

First, you may want to check the requirements for running Customizer:

**Hardware**

* Intel Celeron 1.5 GHz or better is recommended
* 512 MB RAM or more is recommended
* free disk space is at least twice the size of ISO file to be remastered

**Operating System**

* UNIX and UNIX-like (Linux, BSD)

**Core dependencies**

    coreutils sed grep rsync squashfs-tools dbus tar xephyr genisoimage qemu

**Other dependencies (graphical interface and snapshot compression)**

    imagemagick gambas2-gui gambas2-form gambas2-runtime gzip bzip2 xdg-utils qemu-kvm

> `gambas2-*` packages are found in 'universe' repository


## Installation method
To install Customizer, you can either use the script or PPA. The script is able to check and suggest dependencies for Debian, U/K/X/Lubuntu, Linux Mint and Arch Linux. You should be logged as root (or admin) to do the installation. Else, you should always append the commands with `sudo`.

### Install by script (recommended)

Follow the instructions below to install using script.

1. Download the script

   * using your favourite web browser: right-click [[here|https://github.com/downloads/fluxer/Customizer/install.sh]], select "Save Link As..."
   * using Terminal: `wget https://github.com/downloads/fluxer/Customizer/install.sh`

2. Make the script executable

   * using file manager: right-click on `install.sh`; select "Properties"; select "Permissions" tab, tick the checkbox “Allow executing file as program”
   * using Terminal: `chmod +x install.sh`

3. Execute the script

   * using file manager: double-click install.sh, on prompt, select "Run in Terminal"
   * using Terminal: `./install.sh -i`


**On script usage**

   * Use `./install.sh -h` to see available options
   * To install development version, use `./install.sh -d -i`. Note that “-d” is before “-i”.
   * Script download page: https://github.com/fluxer/Customizer/downloads

### Install via PPA

The PPAs are to be used only in U/K/X/Lubuntu compatible system. Since Ubuntu 9.10 (Karmic), PPA can be added directly to Software Sources via APT command (See Method 1). Stable build is recommended for end-users.

**Method 1**

1. Add PPA

    * For stable builds:

            add-apt-repository ppa:customizer-dev-team/stable/ubuntu

    * For development builds:

            add-apt-repository ppa:customizer-dev-team/devel/ubuntu

2. Update package database

        apt-get update

3. Install package

        apt-get install customizer

**Method 2**

1. Add PPA to sources.list

        echo "deb LINK RELEASE main" > /etc/apt/sources.list.d/customizer.list

       > Replace LINK with `http://ppa.launchpad.net/customizer-dev-team/stable/ubuntu` (stable builds) or `http://ppa.launchpad.net/customizer-dev-team/devel/ubuntu` (development builds)

       > Replace RELEASE with release name of your host machine. For example, Ubuntu 10.04 release name is `lucid`. In Terminal, type ` lsb_release -c` to check your release name.

2. Import the signing key:

        apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 9A207A89
   
3. Update package database

        apt-get update

4. Install package

        apt-get get install customizer

**On PPA usage**

   * Launchpad offers help for adding PPA [on this page](https://help.launchpad.net/Packaging/PPA/InstallingSoftware).
   * PPA stable home: https://launchpad.net/~customizer-dev-team/+archive/stable
   * PPA developement home: https://launchpad.net/~customizer-dev-team/+archive/devel

## After installation

Customizer can be run in graphical or command line interface. In either case, you should be logged as root or admin before you can start building a remix. Else, you will be prompt for password.

### Graphical interface (recommended)

The graphical interface has more options than its command line counterpart.

**Method 1**

You can launch Customizer from application menu.

* In desktop environments, go to top or bottom panel and run from `Applications > System > Customizer`
* In window managers, open context menu and run from `System > Administration > Customizer`

The menu path may vary on respective desktop environment and window manager.

**Method 2**

You can launch from Run dialog or Terminal.

* To use Run dialog, press `Alt`+`F2`
* To use Terminal, press `Ctrl`+`Alt`+`T`

Then, type the following command and hit return.

    su-to-root -X -c /opt/Customizer/GUI.gambas

### Command line interface

In Terminal, type the following command and hit return.

    /opt/Customizer/CLI.sh -h

This will display available options when using command line interface. Except -h, rest of options must run with root or administrator privileges. You should always append `sudo` to `/opt/Customizer/CLI.sh [OPTION]` commands.