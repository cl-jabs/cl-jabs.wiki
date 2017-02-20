I didn't want to spend my time to name a tool. So, named it `Just Another Build System`. But, it's abbreviation is **JABS**. Erm... like boxing [jabs](https://en.wikipedia.org/wiki/Jab). I found it funny, so most of other terms were taken from boxing too: `bout`, `round`, `hit`, `promoter` etc. It could be good idea to use similar conversions in feature.

## ``at`` notation

Main JABS delimiter is `@` symbol. Or, just _at_.
There is ``at`` notation in JABS. Ex.: `quicklisp@repository@plugin@jabs`
```
root namespace: jabs
tools:   tools@jabs
core:    core@jabs
plugins: plugin@jabs
```

```
Plygin types:
repository
test
packaging
...
etc
```

Package namespaces used:

base packages:
```
jabs
logger@jabs - logger library
regexp@jabs - regexp library
tools@jabs - jabs tools
core@jabs - core package
```
