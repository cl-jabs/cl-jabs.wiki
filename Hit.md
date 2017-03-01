_Hit_ is basic logical unit in JABS. It's just a peace of lisp code, which performs some single operation (Ex. run unit tests, load dependencies or project plugins, compile or load project etc. Hits used as logical units in [rounds](./Round) and launched sequentially one-by-one . So, when you withing new hit(s), and inseting it into round, please, be patient and insert it to right place there. Hit feature implemented with [core plugin](Plugins%3ACore), named [jabs-hit](Plugins%3ACore%3Ajabs-hit)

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