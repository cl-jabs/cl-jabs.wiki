[Test plugin](Plugins%3ATest), which implements integration with [fiveAM](https://common-lisp.net/project/fiveam/) test framework.

# Usage

1. Mark required files to run them with fiveam plugin: place at the top of each your test file next line `;;; -*- TestEngine: fiveam; -*-`
2. set fiveam@test as regular plugin:
```lisp
(defproject :foo-project
  ...
  :plugins (... fiveam@test ...)
  ...
```