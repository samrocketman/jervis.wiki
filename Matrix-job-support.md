This document is to break down what matrix job support there is within Travis CI so that a common convention or algorithm can be derived.  This would allow an extensible format to be created for matrix job support similar to the lifecycles file.  The format/convention will likely be included in the lifecycles file.

# Android

For [Android projects](http://docs.travis-ci.com/user/languages/android/), `env` and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# C

For [C projects](http://docs.travis-ci.com/user/languages/c/), `env` and `compiler` can be given as arrays to construct a build matrix.

### compiler

Testing against two compilers will create (at least) 2 rows in your build matrix. e.g.

```
compiler:
  - clang
  - gcc
```

# C++

For [C++ projects](http://docs.travis-ci.com/user/languages/cpp/), `env` and `compiler` can be given as arrays to construct a build matrix.

### compiler

Testing against two compilers will create (at least) 2 rows in your build matrix. e.g.

```
compiler:
  - clang
  - gcc
```

# Clojure

For [Clojure projects](http://docs.travis-ci.com/user/languages/clojure/), `env`, `lein`, and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# C Sharp (C#)

[C# projects](http://docs.travis-ci.com/user/languages/csharp/) do not appear to have a matrix build currently.

# D

For [D projects](http://docs.travis-ci.com/user/languages/d/), env and d can be given as arrays to construct a build matrix.

# Erlang

For [Erlang projects](http://docs.travis-ci.com/user/languages/erlang/), `env` and `otp_release` can be given as arrays to construct a build matrix.

# F Sharp (F#)

[F# projects](http://docs.travis-ci.com/user/languages/csharp/) do not appear to have a matrix build currently.

# Go

For [Go projects](http://docs.travis-ci.com/user/languages/go/), `env` and `go` can be given as arrays to construct a build matrix.

# Groovy

For [Groovy projects](http://docs.travis-ci.com/user/languages/groovy/), `env` and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# Haskell

For [Haskell projects](http://docs.travis-ci.com/user/languages/haskell/), `env` and `ghc` can be given as arrays to construct a build matrix.

# Java

For [Java projects](http://docs.travis-ci.com/user/languages/java/), `env` and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# JavaScript (with Node.js)

For [JavaScript/Node.js projects](http://docs.travis-ci.com/user/languages/javascript-with-nodejs/), `env` and `node_js` can be given as arrays to construct a build matrix.

# Julia

For [Julia projects](http://docs.travis-ci.com/user/languages/julia/), `env` and `julia` can be given as arrays to construct a build matrix.

# Objective-C

For [Objective-C projects](http://docs.travis-ci.com/user/languages/objective-c/), `env`, `rvm`, `gemfile`, `xcode_sdk`, and `xcode_scheme` can be given as arrays to construct a build matrix.

# Perl

For [Perl projects](http://docs.travis-ci.com/user/languages/perl/), `env` and `perl` can be given as arrays to construct a build matrix.

# PHP

For [PHP projects](http://docs.travis-ci.com/user/languages/php/), `env` and `php` can be given as arrays to construct a build matrix.

# Python

For [Python projects](http://docs.travis-ci.com/user/languages/python/), `env` and `python` can be given as arrays to construct a build matrix.

# Ruby

For [Ruby projects](http://docs.travis-ci.com/user/languages/ruby/), `env`, `rvm`, `gemfile`, and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# Rust

[Rust projects](http://docs.travis-ci.com/user/languages/rust/) do not appear to have a matrix build currently.

# Scala

For [Scala projects](http://docs.travis-ci.com/user/languages/scala/), `env`, `scala`, and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# Visual Basic

[Visual Basic projects](http://docs.travis-ci.com/user/languages/csharp/) do not appear to have a matrix build currently.