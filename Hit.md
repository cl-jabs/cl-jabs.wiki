_Hit_ is basic logical unit in JABS. It's just a peace of lisp code, which performs some single operation (Ex. run unit tests, load dependencies or project plugins, compile or load project etc. Hits used as logical units in [rounds](./Round) and launched sequentially one-by-one . So, when you withing new hit(s), and inseting it into round, please, be patient and insert it to right place there.

Also, planning to make dependency-based (Makefile-like) hits launching without bouts and rounds (it should be an alternative to bout/round/hit conception).

# Definition

You can define hits in 4 places:
* directly in buildfile as separate definition `defhit`
* in local hits direcotory: `<project_path>/.jabs/share/hits/<hit_name>.hit`
* in user's home hits directory: `${HOME}/.jabs/share/hits/<hit_name>.hit`
* in system hits directory: `<jabs_share_dir>/hits/<hit_name>.hit`

# Syntax

* as `defhit`
```
(defhit :foo-hit ()                ; second argument is for dependencies list. Not implemented yet
  (format t "Hello foo world!~%")) ; hit body
```

* in separate file (in local, user's or system hits directory)

```
(bar-hit ()
  (format t "Hello foo world!~%"))
```

# Functions and variables

* `*jabs-hit-directories*` - list of directories, where JABS searches for hit directories. User can push additional there
* `find-hit <name>` - find hit by name (loads hit file, if not loaded yet).
* `defhit` - macro to define hit
* `insert-hit` [hit-name round-name] - add hit to round as first round
* `append-hit` [hit-name round-name] - add hit to round as last round
* `delete-hit` [hit-name round-name] - delete hit from round
