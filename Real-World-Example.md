Some real world example, how to migrate from autotools/make/asdf to JABS. I decided to make an example with [StumpWM](https://github.com/stumpwm/stumpwm) - common lisp [tiling window manager](https://en.wikipedia.org/wiki/Tiling_window_manager). Its pure common lisp, but builds with autotools/make and [ASDF](https://common-lisp.net/project/asdf/). Let's move it to JABS ([here it is](https://github.com/cl-jabs/stumpwm))!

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
  :plugins (:quicklisp@repository)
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
  :plugins (:quicklisp@repository :make-binary@generic)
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
  (when (not (eq (os-exec "which" '("makeinfo") :output nil) 0))
    (jlog:crit "There is no ``makeinfo'' present in your system. Please, install it firstly")))

;; implement ``xdpyinfo'' presence validation
(defhit stumpwm-validate-xdpyinfo-presence () ()
  (when (not (eq (os-exec "which" '("xdpyinfo") :output nil) 0))
    (jlog:err "There is no ``xdpyinfo'' present in your system. Please, install it for xinerama support")))

;; append ``stumpwm-validate-makeinfo-presence''
;; and ``stumpwm-validate-xdpyinfo-presence'' hits
;; to ``validate'' round
(append-hit :stumpwm-validate-makeinfo-presence :validate)
(append-hit :stumpwm-validate-xdpyinfo-presence :validate)
```
* implement stumpwm documentation generation

```lisp
;; implement stumpwm.texi from Makefile
(defhit stumpwm-texi () ()
  (load "manual.lisp")
  ;; there is no package, named ``stumpwm''
  ;; at hit defining time. So, we just
  ;; make function symbol and call it
  ;; at hit call, but not definition time
  (funcall                              ; call function symbol
   (eval `(function ,(tools@jabs:tosymbol :generate-manual :stumpwm))) ; create function symbol
   )
  )

;; implement target stumpwm.info from Makefile
(defhit stumpwm-info () ()
  (os-exec "makeinfo" '("stumpwm.texi")))
```

* implement _install_ action

Install implemented with autotools, include a lot of configuration parameters: for stumpwm its installation prefix, bindir, datarootdir, modules directory and infodir. We need to add additional configuration parameters, that can can be redefined from CLI

```lisp
(defvar *prefix* (make-pathname :directory '(:absolute "usr" "local")))
(bind-jabs-cli-parameter
 "prefix"
 #'(lambda (x) ;; x is always list of arguments, given to parameter. Ex.: ``-Dparam=arg1,arg2,...''
     (setf *prefix* (pathname-as-directory (parse-namestring (car x))))))
;; redefine it immediately
(process-jabs-cli-parameter "prefix")

(defvar *bindir* (merge-pathnames (make-pathname :directory '(:relative "bin")) *prefix*))
(bind-jabs-cli-parameter
 "bindir"
 #'(lambda (x)
     (setf *bindir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *datarootdir* (merge-pathnames (make-pathname :directory '(:relative "share")) *prefix*))
(bind-jabs-cli-parameter
 "datarootdir"
 #'(lambda (x)
     (setf *datarootdir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *infodir* (merge-pathnames (make-pathname :directory '(:relative "info")) *datarootdir*))
(bind-jabs-cli-parameter
 "infodir"
 #'(lambda (x)
     (setf *infodir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *stumpwm-module-dir* (merge-pathnames
                              (make-pathname :directory '(:relative ".stumpwm.d" "modules"))
                              (user-homedir-pathname)))
(bind-jabs-cli-parameter
 "stumpwm-modules-dir"
 #'(lambda (x)
     (setf *stumpwm-module-dir* (pathname-as-directory (parse-namestring (car x))))))
```

* ...and some unconfigurable variables

```lisp
(defvar *strumpwm-asdf-dir* +jabs-run-directory+)
(defvar *strumpwm-data-dir* (merge-pathnames (make-pathname :directory '(:relative "stumpwm")) *datarootdir*))
```

* finally, implement ``install'' action
```lisp
(defhit stumpwm-install-binary () ()
  (if (file-exists-p "stumpwm") ; check, if binary file already exists
      (progn
        (os-cp "stumpwm" *bindir* :force t)
        (os-exec "chmod" (list "+x" (tostr (make-pathname :directory (pathname-directory (pathname-as-directory *bindir*)) :name "stumpwm")))))
    (jlog:crit "Can not find ``stumpwm'' binary. Please, make binary first"))
  )

(defhit stumpwm-install-info () ()
  (os-mkdir *infodir*)
  (os-cp "stumpwm.info" *infodir* :force t)
  (os-exec "install-info" (list (format nil "--info-dir=~a" *infodir*) (format nil "~a/stumpwm.info" *infodir*))))
```

* Create installation bout and rounds to build and install stumpwm

```lisp
(defround :stumpwm-build-info
  :stumpwm-texi
  :stumpwm-info)
;; add :stumpwm-build-info as part of compile round
;; append it to end of round
(append-hit :stumpwm-build-info :compile)

(defround :stumpwm-install
  :stumpwm-install-binary
  :stumpwm-install-info)

(defbout :install-stumpwm
  :validate
  :initialize
  :compile
  :stumpwm-install)
```

* Finally, implement ``stumpwm-clean'' hit and add it to ``clean'' round from ``clean'' bout
```lisp
(defhit stumpwm-clean () ()
  (os-rm "stumpwm")
  (os-rm "stumpwm.info")
  (os-rm "stumpwm.texi"))
(append-hit :stumpwm-clean :clean)
```

* Operate, build, install
```bash
user@host $ jab # run ``default'' bout to develop, test etc
user@host $ jab -t @make-binary # run ``make-binary'' bout to make ``stumpwm'' binary
user@host $ jab -t @install-stumpwm # run ``install-stumpwm'' to install stumpwm to system
## options -Dprefix=/prefix, -Dbindir=/bindir etc allowed to configure prefix, bindir etc
user@host $ jab -t @clean # clean build directory
```

# Full `build.jab` file

```lisp
;;; -*- Mode: Lisp -*-

(defpackage :stumpwm-system
  (:use :cl :jabs :tools@jabs))
(in-package :stumpwm-system)

(defproject :stumpwm
  :name "StumpWM"
  :author "Shawn Betts <sabetts@vcn.bc.ca>"
  :version "1.0.0"
  :maintainer "David Bjergaard <dbjergaard@gmail.com>"
  ;; :license "GNU General Public License"
  :description "A tiling, keyboard driven window manager"
  :serial t
  ;; jabs part
  :plugins (:quicklisp@repository :make-binary@generic)
  :skeleton :flat
  :bout :default
  :make-binary (:name "stumpwm" :toplevel-function "stumpwm:stumpwm") ;; only if `make-binary@generic` plugin included
  ;; /jabs part
  :depends-on (:alexandria
               :cl-ppcre #-cmu :clx #+sbcl :sb-posix)
  :components ((:file "package")
               (:file "primitives")
               (:file "workarounds")
               (:file "wrappers")
               (:file "pathnames")
               (:file "font-rendering")
               (:file "keysyms")
               (:file "keytrans")
               (:file "kmap")
               (:file "input")
               (:file "core")
               (:file "command")
               (:file "menu")
               (:file "screen")
               (:file "head")
               (:file "group")
               (:file "bindings")
               (:file "events")
               (:file "window")
               (:file "floating-group")
               (:file "tile-window")
               (:file "tile-group")
               (:file "window-placement")
               (:file "message-window")
               (:file "selection")
               (:file "module")
               (:file "ioloop")
               (:file "stumpwm")
               (:file "user")
               (:file "interactive-keymap")
               (:file "iresize")
               (:file "help")
               (:file "fdump")
               (:file "time")
               (:file "mode-line")
               (:file "mode-line-formatters")
               (:file "color")
               (:file "wse")
               ;; keep this last so it always gets recompiled if
               ;; anything changes
               (:file "version")))

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

;; implement ``makeinfo'' presence validation
(defhit stumpwm-validate-makeinfo-presence () ()
  (when (not (eq (os-exec "which" '("makeinfo") :output nil) 0))
    (jlog:crit "There is no ``makeinfo'' present in your system. Please, install it firstly")))

;; implement ``xdpyinfo'' presence validation
(defhit stumpwm-validate-xdpyinfo-presence () ()
  (when (not (eq (os-exec "which" '("xdpyinfo") :output nil) 0))
    (jlog:err "There is no ``xdpyinfo'' present in your system. Please, install it for xinerama support")))

;; append ``stumpwm-validate-makeinfo-presence''
;; and ``stumpwm-validate-xdpyinfo-presence''
;; hits to ``validate'' round
(append-hit :stumpwm-validate-makeinfo-presence :validate)
(append-hit :stumpwm-validate-xdpyinfo-presence :validate)

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

;; implement target stumpwm.info from Makefile
(defhit stumpwm-info () ()
  (os-exec "makeinfo" '("stumpwm.texi")))

;; implement stumpwm.texi from Makefile
(defhit stumpwm-texi () ()
  (load "manual.lisp")
  ;; there is no package, named ``stumpwm''
  ;; at hit defining time. So, we just
  ;; make function symbol and call it
  ;; at hit call, but not definition time
  (funcall                              ; call function symbol
   (eval `(function ,(tools@jabs:tosymbol :generate-manual :stumpwm))) ; create function symbol
   )
  )

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(defvar *prefix* (make-pathname :directory '(:absolute "usr" "local")))
(bind-jabs-cli-parameter
 "prefix"
 #'(lambda (x) ;; x is always list of arguments, given to parameter. Ex.: ``-Dparam=arg1,arg2,...''
     (setf *prefix* (pathname-as-directory (parse-namestring (car x))))))
;; redefine it immediately
(process-jabs-cli-parameter "prefix")

(defvar *bindir* (merge-pathnames (make-pathname :directory '(:relative "bin")) *prefix*))
(bind-jabs-cli-parameter
 "bindir"
 #'(lambda (x)
     (setf *bindir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *datarootdir* (merge-pathnames (make-pathname :directory '(:relative "share")) *prefix*))
(bind-jabs-cli-parameter
 "datarootdir"
 #'(lambda (x)
     (setf *datarootdir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *infodir* (merge-pathnames (make-pathname :directory '(:relative "info")) *datarootdir*))
(bind-jabs-cli-parameter
 "infodir"
 #'(lambda (x)
     (setf *infodir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *stumpwm-module-dir* (merge-pathnames
                              (make-pathname :directory '(:relative ".stumpwm.d" "modules"))
                              (user-homedir-pathname)))
(bind-jabs-cli-parameter
 "stumpwm-modules-dir"
 #'(lambda (x)
     (setf *stumpwm-module-dir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *strumpwm-asdf-dir* +jabs-run-directory+)
(defvar *strumpwm-data-dir* (merge-pathnames (make-pathname :directory '(:relative "stumpwm")) *datarootdir*))

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(defhit stumpwm-install-binary () ()
  (if (file-exists-p "stumpwm") ; check, if binary file already exists
      (progn
        (os-cp "stumpwm" *bindir* :force t)
        (os-exec "chmod" (list "+x" (tostr (make-pathname :directory (pathname-directory (pathname-as-directory *bindir*)) :name "stumpwm")))))
    (jlog:crit "Can not find ``stumpwm'' binary. Please, make binary first"))
  )

(defhit stumpwm-install-info () ()
  (os-mkdir *infodir*)
  (os-cp "stumpwm.info" *infodir* :force t)
  (os-exec "install-info" (list (format nil "--info-dir=~a" *infodir*) (format nil "~a/stumpwm.info" *infodir*))))

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(defround :stumpwm-build-info
  :stumpwm-texi
  :stumpwm-info)
;; add :stumpwm-build-info as part of compile round
;; append it to end of round
(append-hit :stumpwm-build-info :compile)

(defround :stumpwm-install
  :stumpwm-install-binary
  :stumpwm-install-info)

(defbout :install-stumpwm
  :validate
  :initialize
  :compile
  :stumpwm-install)

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(defhit stumpwm-clean () ()
  (os-rm "stumpwm")
  (os-rm "stumpwm.info")
  (os-rm "stumpwm.texi"))
(append-hit :stumpwm-clean :clean)
```