# What is JABS

JABS is project of modern extensible build tool for common lisp ecosystem, inspired by apache maven, ASDF and autotools/make build tools. It extends features of de-facto CL build system ASDF with many things, like build project skeleton, automatic dependencies loading getting and loading (from remote sources also), additional plugins etc. Also, JABS has handy CLI with the `jab` wraper. JABS is back compatible with asdfsdefsystem`, but, of course, it will process classical system without most of new features

Initially JABS project definition looks, like asdf system and `defproject`'s grammar is similar to `asdf:defsystem` with some extensions and back compatible with it. But, project's definition can be simply extended with plugins to perform such operations, like transparent load dependencies from _local path_ or _quicklisp_, or other repository, if you have a plugin (JABS projects are backward compatible with ASDF systems, so it's not a problem to set/load ASDF systems as project's dependencies), start swank server after project loaded, make binary from your source with one command etc. Every plugin can add additional options and/or additional terms to your `defproject` definition in `build.jab` file.

## Reasons and motivation

Once, I started to develop one science project. It's very dynamic project with a lot of meta-programming stuff, so it requires to be covered by tests and to develop interactively with slime. I've wrote some peace of code to mange it, but some one day some requirements changed and I had to rewrite that peace of code (because, some parts were hardcoded there). Than I saw on that peace of code and thought: why I can't do all that stuff with one phrase, like `oh lisp, please, start swank for me`? Why I have to write a lot of code for very common operations? Every time. That was first day of JABS. So, now, I can say: `jab --serve` and load project with swank, can say `hey, lisp! Here are my local libraries, here is quicklisp and here is my project's dependencies. Just resolve all that stuff`, or `oops, I wrote my tests with different test engines. Do something` and so on and so on. It's very extensible system, which is just begins to evolve :)

## A word about wrappers

JABS designed to run in different modes: interactive, non-interactive, quiet, verbose, with many controls or simple commands. So, it's bad idea to run it just as lisp script. Much better to use wrappers

## See also
* [Naming and Convensions](./Naming-And-Convensions)
* [Build/Deploy Process](./Build-and-deployment-process)
