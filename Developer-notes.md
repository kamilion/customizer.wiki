#### Impromptu notes and advice for developing Customizer.

Do you have interest to further develop Customizer, but you don't know where to begin? Then, this page is where you can get started. Below are notes which have been listed in groups, from highest to lowest priority.

#### Basics first

* Installation via `make` for 4.1 releases from the **master** branch based on Python2, using ["injection" method has been noted](https://github.com/clearkimura/Customizer/issues/89#issuecomment-84138964).

#### Improvements

* Upgrading [doesn't work well](https://github.com/clearkimura/Customizer/issues/87#issuecomment-78055486) with some packages, such as [`libpam-systemd`](https://github.com/clearkimura/Customizer/issues/63#issuecomment-54348862) and [other packages](https://github.com/clearkimura/Customizer/issues/66). For now, it has been [somewhat fixed](https://github.com/clearkimura/Customizer/commit/48e7dfd22d87b09ca4d53fd9bf8c5844f7b98f48).
* Look up issues with ["Pending" label](https://github.com/clearkimura/Customizer/labels/Pending), which requires further investigation and come up with proper solution.
* Look up issues with ["Official" label](https://github.com/clearkimura/Customizer/labels/Official), which may be limitation of existing build. Therefore, less priority compared to "Pending".

#### Trivial matters

* Look up issues with ["Feature request" label](https://github.com/clearkimura/Customizer/labels/Feature%20request).

***
If you ever thought of developing all over from start for some reasons, you should read the **Historical reviews** to learn things done in the past and avoid errs in the future.

#### Historical reviews

* Choosing Python over Gambas, with [advantages have been explained](https://github.com/clearkimura/Customizer/wiki/Choosing-Python-over-Gambas).