# Hooks

* `*post-init-hook*` - calls right after initialization step (load JABS core, core plugins, system plugins, `build.jab`, define project and its dependencies). W/O arguments
* `*define-project-hook*` - calls after project defined with defproject (accepts project object as argument)
* `*pre-run-project-hook*` - calls before project launched (accepts project object as argument)
* `*run-project-hook*` - calls when project launched (accepts project object as argument)
* `*post-run-project-hook*` - calls after project launched (accepts project object as argument)
* `*pre-define-plugin-hook*` - calls before plugin defined with defplugin
* `*define-plugin-hook*` - calls when plugin defined (accepts plugin object as argument)
* `*pre-load-plugin-hook*` - calls before plugin loaded (accepts plugin object as argument)
* `*load-plugin-hook*` - calls when plugin loaded (accepts plugin object as argument)

# Add Hook

_macro_ `add-hook` hook symbol.

Symbol must be function symbol or lambda