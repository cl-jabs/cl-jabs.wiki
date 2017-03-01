*Repository plugin type* implements plugins, that can load projects/systems from some local or remote repositories (like, quicklisp). Repository plugin type implemented by [core plugin](Plugins%3ACore), named [jabs-depmanager](Plugins%3ACore%3Ajabs-depmanager). Every *repository plugin* must implement API to get project or it's dependencies from plugin's repository(ies) and load it into lisp processor.

# Set in project

You should set plugin to load (ex. quicklisp@repository):
```lisp
(defproject :foo-project
  :plugins (quicklisp@repository)
...
```

# Plugin's API

* function `find-repository-project <name>` - find project in repository(ies)
* function `load-repository-project <name>` - load project from repository(ies)
* function `remove-repository-project <name>` - remove project in local repository cache (useful for re-download)
* function `repository-project-version <name>` - project version in repository(ies)
* function `update-repository-project-list` - update list of projects in repository(ies)
* function `repository-project-dependencies <name>` - get dependencies list of given project
