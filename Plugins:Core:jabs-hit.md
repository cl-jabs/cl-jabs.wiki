*jabs-hit* is [core plugin](Plugins%3ACore), that implements jabs [hit](./Hit) feature.

# Functions and variables

* `*jabs-hit-directories*` - list of directories, where JABS searches for hit directories. User can push additional there
* `find-hit <name>` - find hit by name (loads hit file, if not loaded yet).
* `defhit` - macro to define hit
* `insert-hit` [hit-name round-name] - add hit to round as first round
* `append-hit` [hit-name round-name] - add hit to round as last round
* `delete-hit` [hit-name round-name] - delete hit from round
