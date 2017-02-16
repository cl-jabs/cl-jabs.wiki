# What is JABS

JABS is maven-like extensible build tool for common lisp ecosystem. Initially JABS project definition looks, like asdf system and `defproject`'s grammar is similar to `asdf:defsystem` with some extensions and back compatible with it. But, project's definition can be simply extended with plugins to perform such operations, like transparent load dependencies from _local path_ or _quicklisp_, or other repository, if you have a plugin (JABS projects are backward compatible with ASDF systems, so it's not a problem to set/load ASDF systems as project's dependencies), start swank server after project loaded, make binary from your source with one command etc. Every plugin can add additional options and/or additional terms to your `defproject` definition in `build.jab` file.

# Reasons and motivation

Once, I started to develop one science project. It's very dynamic project with a lot of meta-programming stuff, so it requires to be covered by tests and to develop interactively with slime. I've wrote some peace of code to mange it, but some one day some requirements changed and I had to rewrite that peace of code (because, some parts were hardcoded there). Than I saw on that peace of code and thought: why I can't do all that stuff with one phrase, like `oh lisp, please, start swank for me`? Why I have to write a lot of code for very common operations? Every time. That was first day of JABS. So, now, I can say: `jab --serve` and load project with swank, can say `hey, lisp! Here are my local libraries, here is quicklisp and here is my project's dependencies. Just resolve all that stuff`, or `oops, I wrote my tests with different test engines. Do something` and so on and so on. It's very extensible system, which is just begins to evolve :)

# A word about wrappers

JABS designed to run in different modes: interactive, non-interactive, quiet, verbose, with many controls or simple commands. So, it's bad idea to run it just as lisp script. Much better to use wrappers

## Questions

Q: Why `project`, but not traditional `system`?
A: Because `project` is not a `system` ;) Project is back compatible with asdf system, but it's quite different things. Ex. project has no stable grammar. It could be extended at your wish. In project you can describe, how to run it etc.

Q: Can I still use my ASDF systems wich JABS?
A: Yes. JABS is integrated with ASDF, so you `defsystem` in JABS is just a macro, which creates JABS project and ASDF system. So, ASDF `defsystem` becomes a `defproject` with `flat` skeleton (for back compatability). And, yes, you can load `*.asd` files with JABS as you did it with ASDF before.

Q: Can I still run my tests, defined for ASDF as part as new flow?
A: Yes, but you should define `asdf@test` in your `plugins` section of your project

Q: Why not ASDF?
A: ASDF is a tool, which have restricted possibilities to perform phases or modern software lifecycle. It can't be simply extended and integrated with external tools. There is no builtin defsystem mechanism to execute tests (you must create another system). There is no mechanism to execute just selected tests. There is no simple mechanism to recompose your build flow or create custom and so on and so on. So, JABS designing and developing to solve most of asdf problems.

Q: Why not quicklisp?
A: It's very special tool, which can just get and load packages. It's very good idea to integrate it to build system. So, you should define smth. like
```lisp
(defproject
  ...
  :depends-on (:alexandria)
  :plugins (:quicklisp@repository)
  ...
  )
```
...and voila! Package will be get from some external repository and loaded to runtime.

Q: Why not ADSF+quicklisp?
A: Every time, when I use ASDF+quicklisp, I write a big piece of code to integrate them to each other. It's really painful to have own "libscotch" to combine asdf and quicklisp and attach it to your every project :) Also, this combination can not run tests, as it does modern build systems (ex. per-file, per-suite, single test or several different tests etc), prepare code to build/deployment (ex. copy files, create directories, create files from templates etc). Of course, you can do it with autotools/Makefile. But, what if we have pure common lisp tool, which can do it all?

# Terms and convensions

I didn't want to spend my time to name a tool. So, named it `Just Another Build System`. But, it's abbreviation is **JABS**. Erm... like boxing [jabs](https://en.wikipedia.org/wiki/Jab). I found it funny, so most of other terms were taken from boxing too: `bout`, `round`, `hit`, `promoter` etc. It could be good idea to use similar conversions in feature

## ``at`` notation

Main JABS delimiter is `@` symbol. Or, just _at_.
There is ``at`` notation in JABS. Ex.: `quicklisp@repository@plugin@jabs`
```
root namespace: jabs
tools:   tools@jabs
core:    core@jabs
plugins: plugin@jabs
```

```
Plygin types:
repository
test
packaging
...
etc
```

Package namespaces used:

base packages:
```
jabs
logger@jabs - logger library
regexp@jabs - regexp library
tools@jabs - jabs tools
core@jabs - core package
```
