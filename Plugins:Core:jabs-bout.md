*Jabs-bout* is [core plugin](Plugins%3ACore), that implements [bout](./Bout) feature.

# Functions and variables

`*jabs-default-bout-name*` - default bout name
`*jabs-bout-directories*` - list of directories, where JABS searches for bouts. User can push additional there
`defbout` - macro to define bout
`find-bout <name>` - find bout by name. Loads bout files automatically, if not loaded yet.

# CLI options

`bouts=<bout-name1>,<bout-name2>,...` - specify custom bouts to run, instead of default, or set in `defproject`

See also [jab](Wrappers%3AJab) wrapper to short bout naming