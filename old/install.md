# Getting repository
* from git <code>git clone https://github.com/cl-jabs/cl-jabs.git</code>

# Preparing

```
cd /where/you/cloned/your/cl-jabs/
user@host cl-jabs $ ./promoter build
```

# Install
a. **install it globally**
```
root@host cl-jabs # ./promoter install --prefix=/usr/local
```

b. **install it locally**
```
user@host cl-jabs $ ./promoter install --prefix ~/bin
```

_NOTE:_ of course, you can use [jab](Wrappers%3Ajab) and other wrappers from current directory without installation

**Also**, you can set `--bindir`, `--libdir`, `--sysconfigdir`, `--datarootdir`, `--docdir` and `--mandir` during installation