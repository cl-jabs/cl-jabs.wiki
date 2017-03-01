*jabs-asdf* is [core plugin], that implements [asdf](https://common-lisp.net/project/asdf/) compatibility layer for JABS. Plugin integrated to JABS and JABS uses it to process asdf systems and (temporary, until that features will be implemented in next JABS releases) to perform some system operations, like compile and load projects.

# How it works

*jabs-asdf* creates additional asdf systems, while project created, with same parameters, as project (where it is possible). Also, it redefines `asdf:defsystem` macro to create projects (instead of systems) and then bind systems to that new projects. Unfortunately, jabs-asdf still not supports asdf directives `:class` and `:default-component-class`. In this case it creates full-featured asdf system and dummy project to allow load it as dependency etc.
