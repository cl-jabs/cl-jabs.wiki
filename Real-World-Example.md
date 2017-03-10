Some real world example, how to migrate from autotools/make/asdf to JABS. I decided to make an example with [StumpWM](https://github.com/stumpwm/stumpwm) - common lisp [tiling window manager](https://en.wikipedia.org/wiki/Tiling_window_manager). Its pure common lisp, but builds with autotools/make and [ASDF](https://common-lisp.net/project/asdf/). Let's move it to JABS!

# Get stumpwm original code

```
git clone https://github.com/stumpwm/stumpwm.git && cd stumpwm
```

# Move project definition from asdf to jabs

JABS is back compatible with asdf. So...
* copy stumpwm.asd to build.jab: `cp stumpwm.asd build.jab`
* replace `defsystem` to `defproject` in `build.jab` file
* replace `:asdf` with `:jabs` and add `:tools@jabs` package:
```lisp
...
(defpackage :stumpwm-system
  (:use :cl :jabs :tools@jabs))
...
```
* add `:quicklisp@repository` plugin as plugin dependency to load dependencies from quicklisp
```lisp
...
(defproject :stumpwm
...
  :plugins (quicklisp@repository)
...
```
* Add skeleton `:flat`, because all lisp files located in project root directory
```lisp
...
(defproject :stumpwm
  ...
  :skeleton :flat
  ...
)
```
...AND... GOGOGO!
```
jab
```

# ...BUT...

But, we need to create binary (because stumpwm initially designed to work as binary)

* Add plugin `make-binary@generic`. This plugin already contains `make-binary` bout and allows to make binaries
```lisp
(defproject :stumpwm
  ...
  :plugins (quicklisp@repository make-binary@generic)
  ...
)
```
* Add binary name and toplevel function
```lisp
(defproject :stumpwm
  ...
  :make-binary (:name "stumpwm" :toplevel-function "stumpwm:stumpwm") ;; only if `make-binary@generic` plugin included
  ...
)
```
...and, make binary:
```
jab -t @make-binary ;; because out default bout is ``default'', but we need to launch ``make-binary'' bout
```

# Install stumpwm

Unfortunately, JABS still can't install projects locally out-of-the-box. It will be implemented with some deployment plugins in future releases. So, let's try to implement this logic directly in `build.jab`.

* Validate some if external binaries exists (xdpyinfo for xinerama and makeinfo for documentation):
```lisp
;; implement ``makeinfo'' presence validation
(defhit stumpwm-validate-makeinfo-presence () ()
  (when (not (os-exec "which" '("makeinfo")))
    (jlog:crit "There is no ``makeinfo'' present in your system. Please, install it firstly")))

;; implement ``xdpyinfo'' presence validation
(defhit stumpwm-validate-xdpyinfo-presence () ()
  (when (not (os-exec "which" '("xdpyinfo")))
    (jlog:err "There is no ``xdpyinfo'' present in your system. Please, install it for xinerama support")))

;; append ``stumpwm-validate-makeinfo-presence'' and ``stumpwm-validate-xdpyinfo-presence'' hits to ``validate'' round
(append-hit :stumpwm-validate-makeinfo-presence :validate)
(append-hit :stumpwm-validate-xdpyinfo-presence :validate)
```
* implement stumpwm documentation generation

```lisp
;; implement target stumpwm.info from Makefile
(defhit stumpwm-info () ()
  (os-exec "makeinfo" '("stumpwm.texi")))

;; implement stumpwm.texi from Makefile
(defhit stumpwm-texi () ()
  (os-exec "sbcl" '("--eval" "\"(progn (load \\\"load-stumpwm.lisp\\\") (load \\\"manual.lisp\\\"))\"" "--eval" "\"(progn (stumpwm::generate-manual) (sb-ext:quit))\"")))
```

* implement _install_ action
```lisp
```