This document is to break down what matrix job support there is so that a common convention or algorithm can be derived.  This would allow an extensible format for matrix job support similar to the lifecycles file and will likely be included in the lifecycles file.

# Android

For Android projects, `env` and `jdk` can be given as arrays to construct a build matrix.

# C

Testing against two compilers will create (at least) 2 rows in your build matrix. e.g.

```
compiler:
  - clang
  - gcc
```

For C projects, `env` and `compiler` can be given as arrays to construct a build matrix.

# C++

For C++ projects, `env` and `compiler` can be given as arrays to construct a build matrix.

# Clojure

For Clojure projects, `env`, `lein`, and `jdk` can be given as arrays to construct a build matrix.