To install Customizer download the install script from [here](https://github.com/fluxer/Customizer/downloads/install.sh). 

**Customizer Installer v0.2**

Features:

    * The installer it-self is portable Bash script
    * Cloning directly from Git
    * Options can be passed with arguments to the script (i.e. -h to see the help message)
    * Optional install of the development version (trigered by -d argument)
    * Provides feature to update Customizer from Git (doesn't checks version, yet)
    * Checks and installs dependecies for the following distributions:
        - Debian
        - Ubuntu
        - Linux Mint
        - Arch Linux

Usage:
    
    1. Download the script to random folder
    2. Make it executable:

      chmod +x install.sh

    3. Run it as root:

      su -c 'install.sh -i'


    That's it!