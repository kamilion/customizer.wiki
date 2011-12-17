## Install

### Before installation

If you are installing to an old machine, we advise you first to check the [system requirements](https://github.com/fluxer/Customizer/wiki/Requirements).

You can install Customizer either using the script or install via PPA.

----
### Using the script (recommended)

1. Download the script

   * using your favourite web browser: right-click [[here|https://github.com/downloads/fluxer/Customizer/install.sh]], select "Save Link As..."
   * using Terminal: `wget https://github.com/downloads/fluxer/Customizer/install.sh`

2. Make the script executable

   * using file manager: right-click on `install.sh`; select "Properties"; select "Permissions" tab, tick the checkbox “Allow executing file as program”
   * using Terminal: `chmod +x install.sh`

3. Execute the script

   * using file manager: double-click install.sh, on prompt, select "Run in Terminal"

           > This method may not work even you launch file manager as root. Use Terminal instead.

   * using Terminal: `./install.sh -i`

           > You should be logged as root (or admin) to execute the script. Else, append `sudo` to command above.

**On script usage**

   * The script takes arguments for procedures. Use `./install.sh -h` to see available options
   * To install development version, use `./install.sh -d -i`. Note that “-d” is before “-i”.
   * Download page: https://github.com/fluxer/Customizer/downloads

----
### Install via PPA

The PPAs are only for Ubuntu compatible system. You should be logged as root (or admin) to do installation. Else when using APT commands, you should always append the following commands with `sudo`.

**Method 1**

1. Add PPA

      > For end-users, we always recommend to install stable builds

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

       > Replace RELEASE with release name of your host machine. For example, Ubuntu 10.04 release name is `lucid`. In Terminal, you can check by this command: ` lsb_release -c`.

2. Import the signing key:

        apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 9A207A89
   
3. Update package database

        apt-get update

4. Install package

        apt-get get install customizer

**On PPA usage**

   * Launchpad offers help on adding PPA [on this page](https://help.launchpad.net/Packaging/PPA/InstallingSoftware).
   * PPA stable home: https://launchpad.net/~customizer-dev-team/+archive/stable
   * PPA developement home: https://launchpad.net/~customizer-dev-team/+archive/devel
