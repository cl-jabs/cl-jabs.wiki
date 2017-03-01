*jabs-operations* is a plugin interface with operation methods

# Functions and variables

* `method load-op (project project) &optional source-force` - load project from standard path (or `source-force`, if required)
* `method load-dependencies-op (project project)` - load project dependencies (using accessible plugins)
* `method compile-op (project project)` - compile project
* `method test-op (project project)` - test project

