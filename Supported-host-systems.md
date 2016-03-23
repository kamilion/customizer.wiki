**Customizer works on these host systems. In general, Customizer supports host system running any Unix and Unix-like operating systems (Linux, BSD).**

#### Tested host system

* Ubuntu 10.04 (Lucid) `32-bit`
* Xubuntu 12.04 (Precise) `32-bit`
* Xubuntu 14.04 (Trusty) `32-bit` `64-bit`
* Linux Mint 17 (Qiana) `32-bit`
* Entropy GNU/Linux `32-bit` `64-bit`
* Debian 7.9 Xfce (Wheezy) `32-bit`

#### Tested guest system

* Xubuntu 12.04 (Precise) `32-bit` [installed on a fixed-allocated VDI](https://github.com/clearkimura/Customizer/issues/29#issuecomment-30635729) using [Oracle VM VirtualBox](https://www.virtualbox.org/) 4.3 `32-bit`
* Ubuntu Mini Remix 14.04 (Trusty) `32-bit` with minimal X, Xfce and LightDM, installed on a fixed-allocated VDI using Oracle VM VirtualBox 5.0 `32-bit`

#### Host system compatibility

For non-Ubuntu system such as Debian, the content of [`Makefile`](https://github.com/clearkimura/Customizer/blob/master/Makefile) may need to be edited prior to creating DEB package. Notably line 10 `PYTHON = python2` should be changed to either `PYTHON = python2.7` or whichever version installed.

By default, `Makefile` hints for `python2-config`, which is a symlink to `python2.7-config`. Unlike Ubuntu, the symlink doesn't exist on Debian. If no changes is made to Makefile, DEB package creation and installation will result in errors.

The listed systems on this page are solely tested by Customizer Development Team and doesn't include every host system that works with Customizer. For more general results, you may view the result from the [user feedback form](https://docs.google.com/forms/d/1ZKASLAHtW6QN3p9w-I-yEaaEUSl5fr6UOuHsMts8omc/viewform).