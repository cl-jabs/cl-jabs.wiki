_Project_ is basic stuff in JABS. It defines project, which should be launched for build/test/deploy or loaded as dependency. Project can be defined with `defproject` macro. It's syntax can be extended, but backward compatible with [ASDF](https://common-lisp.net/project/asdf/)'s `defsystem` macro (implemented as [jabs-asdf](Plugins%3ACore%3Ajabs-asdf) core plugin).

# Loading modes

Project can be launched (validating, solving and loading dependencies, compilation, launching tests, deployment and so on), or loaded as dependency (only solving and loading dependencies, than loading project).

# Definition

Project can be defined with `defproject` macro. It has no completed syntax, because syntax could be extended with external plugins, or, also, directly in buildfile by user. Basically defined only three symbols in `defproject`: `name`, `description`, `pathname` and `plugins`. Other symbols defined in core or other plugins (see [jabs-asdf](Plugins%3ACore%3Ajabs-asdf), [jabs-bout](Plugins%3ACore%3Ajabs-bout), [jabs-depmanager](Plugins%3ACore%3Ajabs-depmanager), [jabs-doc](Plugins%3ACore%3Ajabs-doc), [jabs-hit](Plugins%3ACore%3Ajabs-hit), [jabs-operations](Plugins%3ACore%3Ajabs-operations), [jabs-round](Plugins%3ACore%3Ajabs-round), [jabs-skeleton](Plugins%3ACore%3Ajabs-skeleton) and [jabs-test](Plugins%3ACore%3Ajabs-test) core plugins for additional information)

# build.jab

# Example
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
# Variables and Functions

* `*jabs-current-project*` - current project object, with what we operate. Used in hits and plugins
* `*jabs-project-to-run*` - 
* `find-project <name>` - find project by name
* `bind-project-symbol <symbol> <function>` - defines new symbol for `defproject` and binds some function to this symbol
* `defproject` - defines project
* `project-slot-value` - slot value of project object
 
## Hooks
* `*define-project-hook*` - runs, right after project defined. Accepts project object as argument
* `*pre-run-project-hook*` - runs right before project run. Accepts project object as argument
* `*run-project-hook*` - runs during project run. Accepts project object as argument
* `*post-run-project-hook*` - runs right after project run. Accepts project object as argument