*jabs-round* is [core plugin](Plugins%3ACore), that implements jabs [round](./Round) feature

# Functions and variables

* `*jabs-round-directories*` - list of directories, where JABS searches for round files. User can push additional there
* `find-round <name>` - find round by name (loads round files, if not loaded yet)
* `insert-round` [round-name bout-name] - add round to bout as first round
* `append-round` [round-name bout-name] - add round to bout as last round
* `delete-round` [round-name bout-name] - delete round from bout