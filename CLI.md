Command line interactions implemented with two wrappers: [jn.sh](./wrappers/jn.sh) and [jab](./wrappers/jab). **jn.sh** (is abbrev for "JABS naked") is simple shell script, which launches lisp, defined as environment variable ``LISP`` and transparently proxies CLI arguments as JABS CLI arguments. **jab** is pure common lisp solution, which wraps most useful operations with short options

## -D notation

All jabs CLI params sets with -D (like ''direct'') option without space. Each parameter can accepts value(s) in format ``parameter=value`` or, if it is set of values, ``parameter=value1,value2,...,valueN``. Example:

``jn.sh -Dquiet=nil``