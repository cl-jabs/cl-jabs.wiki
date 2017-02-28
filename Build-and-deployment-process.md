Build/deployment process implemented with core plugins and consists of steps. Here described basic flow without any additional plugins (except core plugins). It can be simply extended with plugins by adding actions to [hooks](Hooks)

1. Loading JABS core and components
2. Loading core plugins
3. Loading system plugins (global, not related to projects)
4. Loading project's build file (typical: `build.jab`)
5. Define project:
  1. Creating project
  2. Checking project syntax
  3. Registering project
  4. Detect if project registering to run
  5. Run `*define-project-hook*`
    1. Run ASDF compatibility layer
5. Run project:
  1. Run `*pre-run-project-hook*`
    1. Run code, linked to symbols bound in defproject
    2. Load project-specific plugins
    3. Initializing JABS [Skeleton](Skeleton) for project (via [Skeleton Core Plugin](Plugins%3ACore%3Ajabs-skeleton))
    4. Run ASDF compatibility layer
    5. Run JABS [Bout](Bout) for project (via [Bout Core Plugin](Plugins%3ACore%3Ajabs-bout))
      1. Run JABS [Round](Round)s for project (via [Round Core Plugin](Plugins%3ACore%3Ajabs-round))
        1. Run JABS [Hit](Hit)s for project (via [Hit Core Plugin](Plugins%3ACore%3Ajabs-hit))

# Project

Defines project, which should be built/deployed. Project can be launched with *bout* (process full build cycle), or only loaded (ex. as dependency). In this case, compilation/testing/deployment phases will not performed.

# Bouts, Rounds and Hits

Project's build/deployment process implemented with 3-level logic: `bout/round/hit`. According to boxing-like naming, *bout* is a sequence of *rounds* and *round* is a sequence of *hits*. *Hit* is an elementary part of build/deployment process.

* **hit** - elementary logical block. Just some lisp/JABS code to perform elementary logical operation, like load project, resolve dependencies etc.
* **round** - logical block which contains sequence of hits. It implements more higher level logic. Ex. round `compile` contains hits `load-dependencies`, `load` and `compile`; round `validate` contains hits `validate-dependencies` and `validate-project`. Also, round can be recomposed or redefined by plugins or user without changing toplevel logic.
* **bout** - toplevel logic unit, which defines project build/deploy process. It is a sequence of
rounds, launched one-by-one, which launches hits one-by-one. Any bout can be bound to any project
