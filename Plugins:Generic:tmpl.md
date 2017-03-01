share/plugins/generic/tmpl/plugin.lisp:(defvar *tmpl-plugin-type* "generic")
share/plugins/generic/tmpl/plugin.lisp:;; (defvar *tmpl-author* :default)
share/plugins/generic/tmpl/plugin.lisp:;; (defvar *tmpl-version* "0.0.1")
share/plugins/generic/tmpl/plugin.lisp:(defbout :tmpl-mkplugin :tmpl-mkplugin)
share/plugins/generic/tmpl/plugin.lisp:(defround :tmpl-mkplugin :tmpl-mkplugin)
share/plugins/generic/tmpl/plugin.lisp:(defun generate-plugin-build-template (name &key
share/plugins/generic/tmpl/plugin.lisp:                                              (skeleton "(:default)")
share/plugins/generic/tmpl/plugin.lisp:                                              (bout "default")
share/plugins/generic/tmpl/plugin.lisp:(defpackage :~a-system
share/plugins/generic/tmpl/plugin.lisp:(defplugin ~a :~a \"~a\"
share/plugins/generic/tmpl/plugin.lisp:(defhit tmpl-mkplugin () ()
share/plugins/generic/tmpl/plugin.lisp:                 (plugin-bout :default)
share/plugins/generic/tmpl/plugin.lisp:             `(defplugin ,(tools@jabs:tosymbol plugin-name) ,plugin-type ,plugin-version
share/plugins/generic/tmpl/project.lisp:(defvar *tmpl-skeleton-name* :default)
share/plugins/generic/tmpl/project.lisp:(defvar *tmpl-author* :default)
share/plugins/generic/tmpl/project.lisp:(defvar *tmpl-version* "0.0.1")
share/plugins/generic/tmpl/project.lisp:(defbout :tmpl-mkproject :tmpl-mkproject)
share/plugins/generic/tmpl/project.lisp:(defround :tmpl-mkproject :tmpl-mkproject)
share/plugins/generic/tmpl/project.lisp:(defun generate-build-template (name &key
share/plugins/generic/tmpl/project.lisp:                                       (skeleton "(:default)")
share/plugins/generic/tmpl/project.lisp:                                       (bout ":default")
share/plugins/generic/tmpl/project.lisp:(defpackage :~a-system
share/plugins/generic/tmpl/project.lisp:(defproject ~a
share/plugins/generic/tmpl/project.lisp:  ;; :repositories (:quicklisp) ;; define some repositories here
share/plugins/generic/tmpl/project.lisp:(defhit tmpl-mkproject () ()
share/plugins/generic/tmpl/project.lisp:                 (project-bout :default)
share/plugins/generic/tmpl/project.lisp:             `(defproject ,(tools@jabs:tostr project-name)
