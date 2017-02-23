## Directories

### Global directories

* bin/ - wrapper binary files and scripts
* etc/ - configuration directory
* lib/ - libraries path (required only on build phase)
* share/ - shared files
  * bouts/
  * hits/
  * images/
  * licenses/ (v.0.2+, optional)
  * plugins/
  * rounds/
  * skeletons/
* src/ - JABS and core plugins files
* test/ - test files

### User directories

* \<USER_HOME\>/.jabs/
  * bouts/
  * hits/
  * images/
  * licenses/ (v.0.2+, optional)
  * plugins/
  * rounds/
  * skeletons/

### Local project direcotories

\<path/to/project/\>/.jabs/
  * bouts/
  * hits/
  * images/
  * licenses/ (v.0.2+, optional)
  * plugins/
  * rounds/
  * skeletons/

## Configfiles

### Global configfiles

* \<PREFIX\>/etc/jabs.conf - Set of options for jabs (overrides by CLI options)
* \<PREFIX\>/etc/alias.conf (v.0.2+) - Set of variables and its values for JABS preprocessor

## Local project configfiles

Local project configs overrides global and located in service directory `.jabs` in the root of your. The hierarchy is:

* .jabs/
  * etc/
    * alias.conf (v.0.2+)
    * jabs.conf (v.0.2+)