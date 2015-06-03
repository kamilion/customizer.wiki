**Impromptu notes and advice for developing Customizer. Do you have interest to further develop Customizer? Get started with the listing below.**

#### Highlighted issues

* Development is not urgent, but required when significant changes happen in Ubuntu and its derivatives. You could be the [next developer for Customizer](https://github.com/clearkimura/Customizer/issues/70).

* Installation via `make` for 4.1 releases from the **master** branch based on Python2, using ["injection" method has been noted](https://github.com/clearkimura/Customizer/issues/89#issuecomment-84138964) and [noted again](https://github.com/clearkimura/Customizer/issues/101#issuecomment-105652550).

* Upgrading [doesn't work well](https://github.com/clearkimura/Customizer/issues/87#issuecomment-78055486) with some packages, such as [`libpam-systemd`](https://github.com/clearkimura/Customizer/issues/63#issuecomment-54348862) and [other packages](https://github.com/clearkimura/Customizer/issues/66). For now, it has been [somewhat fixed](https://github.com/clearkimura/Customizer/commit/48e7dfd22d87b09ca4d53fd9bf8c5844f7b98f48).

* Working directory [pathname with non-ASCII](https://github.com/clearkimura/Customizer/issues/93#issuecomment-90201425) causing ISO image cannot be extracted. Because [Python2 defaults to ASCII encoding](https://docs.python.org/2/howto/unicode.html#encodings). Commit [`f3bdc01`](https://github.com/clearkimura/Customizer/commit/f3bdc01f5a2ca80f19115e11dbe59925498ea300) has resolved this, but [may not be all](https://github.com/clearkimura/Customizer/issues/93#issuecomment-102869864).

#### Miscellaneous

1. Issues with [Pending](https://github.com/clearkimura/Customizer/labels/Pending) label, which requires investigation and proper solution.
2. Issues with [Official](https://github.com/clearkimura/Customizer/labels/Official) label, which may be limitation of existing build.
3. Issues with [Feature request](https://github.com/clearkimura/Customizer/labels/Feature%20request) label.

#### Historical reviews

You should read this column to learn things done in the past and avoid errs in the future.

* Choosing Python over Gambas, with [advantages have been explained](https://github.com/clearkimura/Customizer/wiki/Choosing-Python-over-Gambas).