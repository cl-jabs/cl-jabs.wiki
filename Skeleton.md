_Skelethon_ - files and directories placement template, which used during build and deployment process by JABS. As usual it contains source, test, binary, library, cache etc paths. Skeleton feature implemented as [core plugin](Plugins%3ACore) [jabs-skeleton](Plugins%3ACore%3Ajabs-skeleton)

# Definition

You can define skeletons in 4 ways places:
* directly in buildfile, using `defskeleton` macro
* in local skeletons direcotory: `<project_path>/.jabs/share/skeletons/<skeleton_name>.skl`
* in user's home directory: `${HOME}/.jabs/skeletons/<skeleton_name>.skl`
* in system skeletons directory: `<jabs_share_dir>/skeletons/<skeleton_name>.skl`

# Syntax

Skelethons has 2 types of directories and files: required and optional. So, if you initializing skeleton, you can initialize just only required direcotories or initialize all directories forced.

* as `defskeleton`
```
(defskeleton :foo-skeleton
  :src ("src" :required) ;; TODO: add working mode definition
  :lib "lib"
  :doc ("doc" :required)
  :conf "conf"
  :test ("src/tests" :required)
  :share "share"
  :contrib "contrib"
  :script "script"
  :cache "/tmp/cache"
  :readme-file "README"
  :license-file "LICENSE"
  :install-file "INSTALL")
```

* in separate file (in local, user's home or system skeletons directory)

```
(bar-skeleton
  :src ("src" :required) ;; TODO: add working mode definition
  :lib "lib"
  :doc ("doc" :required)
  :conf "conf"
  :test ("src/tests" :required)
  :share "share"
  :contrib "contrib"
  :script "script"
  :readme-file "README"
  :license-file "LICENSE"
  :install-file "INSTALL")
```
## Set in project

Skeleton can be set for project with `:skeleton` keyword:
```lisp
(defproject :foo-project
  ...
  :skeleton :bar-skeleton
  ;; or at your option
  :skeleton (:bar-skeleton :force)
  ...
  )
```

# Files and directories, can be defined with skeletons

`name`, `src`, `bin`, `lib`, `doc`, `share`, `test`, `contrib`, `conf`, `public`, `script`, `cache`, `log`, `opt`, `tmp` `target`, `readme-file`, `license-file`, `install-file`