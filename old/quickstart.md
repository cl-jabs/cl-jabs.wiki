# Quickstart

## Install
1. Fetch from repo:
 ```bash
 git clone https://cosmonaut@bitbucket.org/cosmonauts_default_team/cl-jabs.git
 ```

2. Bootstrap:
 ```bash
 cd cl-jabs && ./bootstrap.sh
 ```

3. Install system wild (optionally):
 ```bash
 sudo ln -s $PWD/src/wrappers/jn/jn.sh /usr/local/bin/
 ```
    NOTE: `jab` util is your friend (not yet. Use jn.sh still)

## Generate and prepare project

So, We are ready to go

1. Create your project and cd there:
 ```bash
 mkdir /path/to/your/source/code/my_project_name
 # ...
 # use create files, develop a code, use git, do something, like you're developer
 # ...
 cd /path/to/your/source/code/my_project_name
 ```

2. Create project buildfile template
 ```bash
 jn.sh -Dbouts=tmpl-mkproject -Dplugins=tmpl@generic -Dtmpl-skelethon=flat
 ```

3. Open generated `build.jab` file and edit it at your own customs (fill free to use asdf:defsystem syntax)

## Runn project
1. Go go go!
 ```bash
 jn.sh -Dprojects=my_project_name
 ```