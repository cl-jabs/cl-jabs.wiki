jabs-skeleton is [core plugin](Plugins%3ACore), that implements jabs [skeleton](./Skeleton) feature.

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
