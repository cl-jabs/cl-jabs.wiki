# A word about wrappers

JABS designed to run in different modes: interactive, non-interactive, quiet, verbose, with many controls or simple commands. So, it's bad idea to run it just as lisp script. Much better to use wrappers

# Standard wrappers

* [jab](Wrappers%3Ajab) - Just Another Builder (default, CLI)
* [jn.sh](Wrappers%3Ajn.sh) - JABS Naked (simple script, recommended for development, CLI)
* jabslime - [SLIME](https://common-lisp.net/project/slime/) module to run and interact with JABS and JABS project (**planned**, interactive, emacs)