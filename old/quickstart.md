# Quickstart

## Installing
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

## Generating and preparing project

So, We are ready to go

1. Create project
 ```bash
 cd /path/to/your/source/code/project_name
 ```

2. Create project template
 ```bash
 jn.sh -Dbouts=tmpl-mkproject -Dplugins=tmpl@generic -Dtmpl-skelethon=flat
 ```

3. Open generated `build.jab` file and edit it at your own customs (fill free to use asdf:defsystem syntax)

4. Run project
 ```bash
 jn.sh -Dprojects=project_name
 ```