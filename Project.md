_Project_ is basic stuff in JABS. It defines project, which should be launched or loaded as dependency. Project can be defined with `defproject` macro. It's syntax can be extended, but backward compatible with [ASDF](https://common-lisp.net/project/asdf/)'s `defsystem` macro (implemented as [jabs-asdf](Plugins:Core:jabs-asdf) core plugin).

# Loading modes

Project can be launched (validating, solving and loading dependencies, compilation, launching tests, deployment and so on), or loaded as dependency (only solving and loading dependencies, than loading project).

# Definition

Project can be defined with `defproject` macro. It has no completed syntax, because syntax could be extended with external plugins, or, also, directly in buildfile by user. Basically defined only three symbols in `defproject`: `name`, `description`, `pathname` and `plugins`. Other symbols defined in core or other plugins (see [jabs-asdf](Plugins:Core:jabs-asdf), [jabs-bout](Plugins:Core:jabs-bout), [jabs-depmanager](Plugins:Core:jabs-depmanager), [jabs-doc](Plugins:Core:jabs-doc), [jabs-hit](Plugins:Core:jabs-hit), [jabs-operations](Plugins:Core:jabs-operations), [jabs-round](Plugins:Core:jabs-round), [jabs-skeleton](Plugins:Core:jabs-skeleton) and [jabs-test](Plugins:Core:jabs-test) core plugins for additional information)

## Example
```lisp
(defproject :foo-project
  :name "FOO-PROJECT"
  :author "Foo Bar <foo.bark@dev.null>"
  :version "1.0"
  :maintainer "Foo Bar <foo.bark@dev.null>"
  :license "GNU General Public License version 3"
  :description "This is just sample project"
  :serial t
  :skeleton (:default :force)
  :bout :default
  :depends-on (:cl-actors)
  :pathname "the/pathname"
  :hits ((:compile :depends-on (:verify) (format t "compilation"))
      (:verify (format t "verification")))
  :components ((:file "package")
               (:file "foo")))
```
