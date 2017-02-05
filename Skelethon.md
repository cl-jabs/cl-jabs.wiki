_Skelethon_ - files and directories placement template, which used during build and deployment process by JABS. As usual it contains source, test, binary, library, cache etc paths. Skeleton feature implemented as core plugin

# Definition

You can define skelethons in 4 ways places:
* directly in buildfile, using `defskelethon` macro
* in local skelethons direcotory: `<project_path>/.jabs/share/skelethons/<skeleton_name>.skl`
* in user home directory: `<USER_HOME>/.jabs/skelethons/<skeleton_name>.skl`
* in system skelethons directory: `<jabs_share_dir>/skelethons/<skeleton_name>.skl`

# Syntax

Skelethons has 2 types of directories and files: required and optional. So, if you initializing skelethon, you can initialize just only required direcotories or initialize all directories forced

* as `defskelethon`
```
(defskelethon :baz-skelethon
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

* in separate file (in local, user's home or system skelethons directory)

```
(qux-skelethon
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

# Files and directories, can be defined with skeletons

`name`, `src`, `bin`, `lib`, `doc`, `share`, `test`, `contrib`, `conf`, `public`, `script`, `cache`, `log`, `opt`, `tmp` `target`, `readme-file`, `license-file`, `install-file`

# Hacking

* Getting some skeleton directory: `(get-skelethon-<directory> <skelethon_object>)`
* Getting project skelethon: `(get-project-skeleton <project_object>)`
* Find skeleton: `(find-skeleton <name>)`
* Initialize skeleton: `(initialize-skeleton <skeleton_object> &key prefix force)