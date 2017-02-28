_Skelethon_ - files and directories placement template, which used during build and deployment process by JABS. As usual it contains source, test, binary, library, cache etc paths. Skeleton feature implemented as core plugin

# Definition

You can define skeletons in 4 ways places:
* directly in buildfile, using `defskeleton` macro
* in local skeletons direcotory: `<project_path>/.jabs/share/skeletons/<skeleton_name>.skl`
* in user's home directory: `${HOME}/.jabs/skeletons/<skeleton_name>.skl`
* in system skeletons directory: `<jabs_share_dir>/skeletons/<skeleton_name>.skl`

# Syntax

Skelethons has 2 types of directories and files: required and optional. So, if you initializing skeleton, you can initialize just only required direcotories or initialize all directories forced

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

# Files and directories, can be defined with skeletons

`name`, `src`, `bin`, `lib`, `doc`, `share`, `test`, `contrib`, `conf`, `public`, `script`, `cache`, `log`, `opt`, `tmp` `target`, `readme-file`, `license-file`, `install-file`

# Functions and variables

* `*jabs-skeleton-directories*` - list of directories, where JABS searches for skeleton files. User can push additional there
* `*jabs-default-skeleton-name*` - default skeleton name
* `defskeleton` - macro to define skeleton
* `find-skeleton <name>` - find skeleton by name
* `find-project-skeleton <project_object>` - find skeleton, set for corresponding project (fallback to default)

**Get corresponding skeleton's file/directory path**

* `get-skeleton-name <skeleton_object>`
* `get-skeleton-src <skeleton_object>`
* `get-skeleton-bin <skeleton_object>`
* `get-skeleton-lib <skeleton_object>`
* `get-skeleton-doc <skeleton_object>`
* `get-skeleton-share <skeleton_object>`
* `get-skeleton-test <skeleton_object>`
* `get-skeleton-contrib <skeleton_object>`
* `get-skeleton-conf <skeleton_object>`
* `get-skeleton-public <skeleton_object>`
* `get-skeleton-script <skeleton_object>`
* `get-skeleton-cache <skeleton_object>`
* `get-skeleton-log <skeleton_object>`
* `get-skeleton-template <skeleton_object>`
* `get-skeleton-opt <skeleton_object>`
* `get-skeleton-tmp <skeleton_object>`
* `get-skeleton-target <skeleton_object>`
* `get-skeleton-readme-file <skeleton_object>`
* `get-skeleton-license-file <skeleton_object>`
* `get-skeleton-install-file <skeleton_object>`


# Hacking

* Getting some skeleton directory: `(get-skeleton-<directory> <skeleton_object>)`
* Getting project skeleton: `(get-project-skeleton <project_object>)`
* Find skeleton: `(find-skeleton <name>)`
* Initialize skeleton: `(initialize-skeleton <skeleton_object> &key prefix force)`
