*jabs-depmanager* is [core plugin](Plugins%3ACore), that implements dependencies resolving and loading feature. It implements [repository plugin type](Plugins%3ARepository) with specific API, that should be implemented by repository plugins to take part in dependencies resolving and loading process.

# API

* function `find-repository-project <name>` - find project in repository(ies)
* function `load-repository-project <name>` - load project from repository(ies)
* function `remove-repository-project <name>` - remove project in local repository cache (useful for re-download)
* function `repository-project-version <name>` - project version in repository(ies)
* function `update-repository-project-list` - update list of projects in repository(ies)
* function `repository-project-dependencies <name>` - get dependencies list of given project
