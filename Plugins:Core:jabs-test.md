(defmacro filter-project-test-plugins (project)
(defgeneric get-project-test-files (project plugin)
(defmethod get-project-test-files ((project project) (plugin plugin))
(defgeneric run-single-test-with-plugins (name  project)
(defmethod run-single-test-with-plugins (name (project project))
(defgeneric run-single-suite-with-plugins (name project)
(defmethod run-single-suite-with-plugins (name (project project))
(defgeneric run-all-tests-with-plugins (project)
(defmethod run-all-tests-with-plugins ((project project))
;; defun register-test-report-format
(defgeneric run-tests (project)
(defmethod run-tests ((project project))

# API

* function `run-single-test <name> <suite>` - run single test with 
* function `run-single-suite <name>` - run single test suite
* function `run-all-tests ()` - run all tests from all suites
