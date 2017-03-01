*jabs-test* is [core plugin](Plugins%3ACore), that implements test running and reporting feature. It implements [test plugin type](Plugins%3ATest) with specific API, that should be implemented by test plugins to take part tests launching with selected test engine. Different tests for project can be written with different test engines (like, [clunit](http://tgutu.github.io/clunit/), [fiveam](https://common-lisp.net/project/fiveam/) etc. See list of test plugins at [home](./Home))

# Bind test engine to file

cl-jabs can detect engine with what test file should be launched (if corresponding plugin exists). User should put header, like:
```lisp
;;; -*- TestEngine: fiveam; -*-
```
at the top of file

# API

* function `run-single-test <name> <suite>` - run single test with 
* function `run-single-suite <name>` - run single test suite
* function `run-all-tests ()` - run all tests from all suites
