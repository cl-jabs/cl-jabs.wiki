[Repository plugin](Plugins%3ARepository), which implements integration with quicklisp to get and load quicklisp packages as JABS projects. It uses [quicklisp-bootstrap](https://github.com/quicklisp/quicklisp-bootstrap) to initialize local quicklisp setup in [skeleton's](./Skeleton) cache directory and works with it.

# Usage

You can use it as system, or regular plugin

* as system plugin:
```bash
jab ... -Dsystem-plugins=...,quicklisp@repository,...
```
* as regular plugin:
```lisp
(defproject :foo-project
  ...
  :plugins (... quicklisp@repository ...)
  ...
```