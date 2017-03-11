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

Install implemented with autotools, include a lot of configuration parameters: for stumpwm its installation prefix, bindir, datarootdir, modules directory and infodir. We need to add additional configuration parameters, that can can be redefined from CLI

```lisp
(defvar *prefix* (make-pathname :directory '(:absolute "usr" "local")))
(bind-jabs-cli-parameter
 "prefix"
 #'(lambda (x) ;; x is always list of arguments, given to parameter. Ex.: ``-Dparam=arg1,arg2,...''
     (setf *prefix* (pathname-as-directory (parse-namestring (car x))))))
;; redefine it immediately
(process-jabs-cli-parameter "prefix")

(defvar *bindir* (merge-pathnames *prefix* (make-pathname :directory '(:relative "bin"))))
(bind-jabs-cli-parameter
 "bindir"
 #'(lambda (x)
     (setf *bindir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *datarootdir* (merge-pathnames *prefix* (make-pathname :directory '(:relative "share"))))
(bind-jabs-cli-parameter
 "datarootdir"
 #'(lambda (x)
     (setf *datarootdir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *infodir* (merge-pathnames *datarootdir* (make-pathname :directory '(:relative "info"))))
(bind-jabs-cli-parameter
 "infodir"
 #'(lambda (x)
     (setf *infodir* (pathname-as-directory (parse-namestring (car x))))))

(defvar *stumpwm-module-dir* (merge-pathnames 
                              (user-homedir-pathname) 
                              (make-pathname :directory '(:relative ".stumpwm.d" "modules")))) 
(bind-jabs-cli-parameter 
 "stumpwm-modules-dir" 
 #'(lambda (x) 
     (setf *stumpwm-module-dir* (pathname-as-directory (parse-namestring (car x))))))
```

* ...and some unconfigurable variables

```lisp
(defvar *strumpwm-asdf-dir* *jabs-run-directory*)
(defvar *strumpwm-data-dir* (merge-pathnames *datarootdir* (make-pathname :directory '(:relative "stumpwm"))))
```

* finally, implement ``install'' action
```lisp
(defhit stumpwm-install-binary () ()
  (if (file-exists-p "stumpwm") ; check, if binary file already exists
    (progn
      (os-cp "stumpwm" *bindir*)
      (os-exec "chmod" (list "+x" (make-pathname :directory (pathname-directory *bindir*) :name "stumpwm"))))
    (jlog:crit "Can not find "stumpwm" binary. Please, make binary first"))
)

(defhit stumpwm-install-info () ()
  (os-cp "stumpwm.info" *infodir*)
  (os-exec "install-info" (list (format nil "--info-dir=~a" *infodir*) (format nil "~a/stumpwm.info" *infodir*))))
```

* Create installation rounds to build and install stumpwm

```lisp
(defround :stumpwm-build-info
  :stumpwm-texi
  :stumpwm-info)
(append-hit :stumpwm-build-info :compile)

(defround :stumpwm-install
  :stumpwm-install-binary
  :stumpwm-install-info)
```

* Create separate bout install-stumpwm (option 1)
```
(defbout :install-stumpwm
  :validate
  :initialize
  :stumpwm-install
)
```

* Append round to `default` bout
```lisp
(append-round :install-stumpwm :default)
```

# Full `build.jab` file
```lisp
;;; -*- Mode: Lisp -*-

(defpackage :stumpwm-system
  (:use :cl :jabs :tools@jabs))
(in-package :stumpwm-system)

;; This is a hack for debian because it calls cmucl's clx
;; cmucl-clx. *very* annoying. I don't actually know if debian still
;; does this.
#+cmu (progn
          (ignore-errors (require :cmucl-clx))
          (ignore-errors (require :clx)))

(defproject :stumpwm
  :name "StumpWM"
  :author "Shawn Betts <sabetts@vcn.bc.ca>"
  :version "0.9.9"
  :maintainer "David Bjergaard <dbjergaard@gmail.com>"
  ;; :license "GNU General Public License"
  :description "A tiling, keyboard driven window manager" 
  :serial t
  ;; jabs extension
  :skeleton :flat
  :plugins (:quicklisp@repository ;; it's very common plugin, that allows to get dependencies from quicklisp
            :make-binary@generic ;; we need to make a binaries, while build stumpwm
            )
  :make-binary (:name "stumpwm"
                :toplevel-function "stumpwm:stumpwm"
                )
  ;; /jabs extension
  :depends-on (:cl-ppcre #-cmu :clx #+sbcl :sb-posix)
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
               (:file "tile-group")
               (:file "tile-window")
               (:file "window-placement")
               (:file "message-window")
               (:file "selection")
               (:file "module")
               (:file "ioloop")
               (:file "stumpwm")
               (:file "user")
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

;; now, we have ``default'' bout and ``make-binary'' bout from ``make-binary@generic'' plugin (see, :plugins keyword in defproject)
;; require to implement:
;; * autoconf-like preprocessor
;; * documentation generation
;; * installation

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

;; implement target stumpwm.info from Makefile
(defhit stumpwm-info () ()
  (os-exec "makeinfo" '("stumpwm.texi")))

;; implement stumpwm.texi from Makefile
(defhit stumpwm-texi () ()
  (os-exec "sbcl" '("--eval" "\"(progn (load \\\"load-stumpwm.lisp\\\") (load \\\"manual.lisp\\\"))\"" "--eval" "\"(progn (stumpwm::generate-manual) (sb-ext:quit))\"")))

;; ;;; implement autotools preprocessor
;; ;; variables:
;; ;; @MODULE_DIR@ - "${HOME}/.stumpwm.d/modules, configurable
;; ;; @STUMPWM_ASDF_DIR@ - pwd
;; ;; @LISP_PROGRAM@ - /usr/bin/sbcl, configurable
;; ;; @datarootdir@ - configurable
;; ;; @prefix@ - /usr/local, configurable
;; ;; @exec_prefix@ - @prefix@/bin, configurable
;; ;; @bindir@ - @prefix@/bin, configurable
;; ;; @infodir@ - @prefix@/bin, configurable
;; ;; @LISP@ - sbcl

;; (defvar *stumpwm-module-dir* (merge-pathnames
;;                               (user-homedir-pathname)
;;                               (make-pathname :directory '(:relative ".stumpwm.d" "modules"))))
;; (bind-jabs-cli-parameter
;;  "stumpwm-modules-dir"
;;  #'(lambda (x)
;;      (setf *stumpwm-module-dir* (pathname-as-directory (parse-namestring (car x))))))

;; (defvar *strumpwm-asdf-dir* *jabs-run-directory*)
;; (defvar *prefix* (make-pathname :directory '(:absolute "usr" "local")))
;; (bind-jabs-cli-parameter
;;  "prefix"
;;  #'(lambda (x)
;;      (setf *prefix* (pathname-as-directory (parse-namestring (car x))))))

;; (defvar *exec-prefix* nil)
;; (bind-jabs-cli-parameter
;;  "exec-prefix"
;;  #'(lambda (x)
;;      (setf *exec-prefix* (pathname-as-directory (parse-namestring (car x))))))

;; (defvar *bindir* (merge-pathnames *stumpwm-prefix* (make-pathname :directory '(:relative "bin"))))
;; (bind-jabs-cli-parameter
;;  "bindir"
;;  #'(lambda (x)
;;      (setf *bindir* (pathname-as-directory (parse-namestring (car x))))))

;; (defvar *infodir* nil)
;; (bind-jabs-cli-parameter
;;  "infodir"
;;  #'(lambda (x)
;;      (setf *infodir* (pathname-as-directory (parse-namestring (car x))))))

;; (defvar *datarootdir* nil)
;; (bind-jabs-cli-parameter
;;  "datarootdir"
;;  #'(lambda (x)
;;      (setf *datarootdir* (pathname-as-directory (parse-namestring (car x))))))

;; (process-jabs-cli-parameter "prefix")
;; (process-jabs-cli-parameter "exec-prefix")
;; (process-jabs-cli-parameter "bindir")
;; (process-jabs-cli-parameter "infodir")
;; (process-jabs-cli-parameter "datarootdir")
;; (process-jabs-cli-parameter "stumpwm-modules-dir")

;; (defhit stumpwm-preprocessor () ()
;;   (let ((files (os-find *jabs-run-directory* :type :file :extension "in")))
;;     (dolist (f files)
;;       (with-open-file (s (make-pathname :directory (pathname-directory f) :name (pathname-name f))
;;                          :direction :output
;;                          :if-exists :supersede
;;                          :if-does-not-exist :create)
;;                       (format s
;;                               (re@jabs::replace-string-all
;;                                (re@jabs::replace-string-all (os-cat file) "@MODULE_DIR@" *stumpwm-modules-dir*)
;;                                "@STUMPWM_ASDF_DIR@"
;;                                *jabs-run-directory*))))))

;; ;; implement ``install'' target from Makefile
;; (defhit stumpwm-install () ()
  

;; ;; AC_OUTPUT(make-image.lisp)
;; ;; AC_OUTPUT(load-stumpwm.lisp)
```