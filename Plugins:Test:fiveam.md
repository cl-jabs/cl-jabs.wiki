[Test plugin](Plugins%3ATest), which implements integration with [fiveAM](https://common-lisp.net/project/fiveam/) test framework.

# Usage

* Mark required files to run them with fiveam plugin: put at the top of file line
```lisp
;;; -*- TestEngine: fiveam; -*-
```
* set fiveam@test as regular plugin:
```lisp
(defproject :foo-project
  ...
  :plugins (... fiveam@test ...)
  ...
```