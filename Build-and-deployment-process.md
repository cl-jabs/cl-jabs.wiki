Build/deployment process implemented with core plugins and consists of steps: 

1. initializing [skeleton](Skeleton)
2. loading [plugins](Plugin)
3. launching [bout](Bout)

### Initializing Skeleton

Initializing skeleton means, that JABS will loads it and checks if all required directories and files had been created.

### Loading Plugins

Project plugins loading defined as separate step, because early plugins loading required. Needed to extend JABS with all features and all additional options and/or actions before project launching. Plugins still does not support loading other plugins as dependencies, and loads just one-by-one. So, plugins definition order matters:
```lisp
:plugins (:fiveam@test :quicklisp@repository)
```
will not work (except, if you have local `fiveam` library, which is dependency of plugin `fiveam@test`), because plugin `fiveam@test` will be loaded before `quicklisp@repository` and can't use quicklisp's remote loading features.
```lisp
:plugins (:quicklisp@repository :fiveam@test)
```
will work. Initially `quicklisp@repository` adds it's features to repositories and adds remote loading feature. Than `fiveam@test` loads `fiveam` as it's dependency, than loads itself.

### Launching Bout

_Bout_ consists of [rounds](Round), launched one-by-one. Every _round_ consists of [hits](Hit), which are very basic logical blocks, that implements imperative validate, verify, build, deployment or other logic directly as piece of common lisp code. 

**HIT EXAMPLE** (from file `clean.hit`)
```lisp
;; -*- mode: lisp -*-
(clean :depends-on ()
       (let ((target-dir
              (or
               (try (get-skeleton-target (find-skeleton (project-slot-value *jabs-current-project* 'skeleton))))
               (try (get-skeleton-target (find-skeleton (car (project-slot-value *jabs-current-project* 'skeleton))))))))
         (when target-dir
           (os-rm target-dir :recursive t))))
```

Rounds implements build step logic and consists of hits, launched one-by-one in round. For example, round `validate` contains hits `validate-dependencies` and `validate-project`. So, every hit in round does his own job, but round implements more abstract logic (completely project validation in this case). Also, this round can be extended with some other pre-build validation hits if it does not break main round idea: to verify project before build it.

**ROUND EXAMPLE** (from file `validate.rd`)
```lisp
;; -*- mode: lisp -*-
(:validate
 :validate-dependencies
 :validate-project
 )
```

Same round can be used for building different/custom bouts as basic abstract logical block.

**NOTE**: several bouts can be launched one-by-one during one build:
```bash
jab @default @make-binary @clean
```

**NOTE:** hits could be launched not in rounds/bouts, but just as dependencies of each other (Makefile-like behavior), so, when you launches some hit directly, it launches recursively all its dependencies firstly, than launches itself. No round, no bouts, <del>no rules</del>. This feature, called `freefight` declared in hit definition syntax (as `:depends-on` option), but **still not implemented**