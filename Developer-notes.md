**Impromptu notes and advice for developing Customizer. This page may be useful for the contributors to get started before looking into [known issues](https://github.com/clearkimura/Customizer/issues).**

#### New section

#### Historical reviews

You should read this column to learn things done in the past and avoid errs in the future.

* Choosing Python over Gambas, with [advantages have been explained](https://github.com/clearkimura/Customizer/wiki/Choosing-Python-over-Gambas).

* Installation via `make` for 4.1 releases from the **master** branch based on Python2, using "injection" method [has been noted](https://github.com/clearkimura/Customizer/issues/89#issuecomment-84138964) and [noted again](https://github.com/clearkimura/Customizer/issues/101#issuecomment-105652550).

* Working directory [pathname with non-ASCII](https://github.com/clearkimura/Customizer/issues/93#issuecomment-90201425) causing ISO image cannot be extracted. Because [Python2 defaults to ASCII encoding](https://docs.python.org/2/howto/unicode.html#encodings). Commit [`f3bdc01`](https://github.com/clearkimura/Customizer/commit/f3bdc01f5a2ca80f19115e11dbe59925498ea300) has resolved this, but [may not be all](https://github.com/clearkimura/Customizer/issues/93#issuecomment-102869864).