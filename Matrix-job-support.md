This document is to break down what matrix job support there is within Travis CI so that a common convention or algorithm can be derived.  This would allow an extensible format to be created for matrix job support similar to the lifecycles file.  The format/convention will likely be included in the lifecycles file.

* [Matrix Exclusion](#matrix-exclusion) (applies to all languages)
* [Android](#android)
* [C](#c)
* [C++](#c-1)
* [Clojure](#clojure)
* [C#](#c-sharp-c)
* [D](#d)
* [Erlang](#erlang)
* [F#](#f-sharp-f)
* [Go](#go)
* [Groovy](#groovy)
* [Haskell](#haskell)
* [Java](#java)
* [JavaScript (with Node.js)](#javascript-with-nodejs)
* [Julia](#julia)
* [Objective-C](#objective-c)
* [Perl](#perl)
* [PHP](#php)
* [Python](#python)
* [Ruby](#ruby)
* [Rust](#rust)
* [Scala](#scala)
* [Visual Basic](#visual-basic)

# Matrix exclusion

Matrix exclusion builds a string which excludes certain build combinations from the matrix.  This follows the same conventions as Travis CI in their [build matrix documentation](http://docs.travis-ci.com/user/build-configuration/#The-Build-Matrix).

### Exclusion

The following is an example where changing Java versions for MRI ruby doesn't make sense because it is not Java based.  It should be excluded.

```yaml
language: ruby
rvm:
  - 1.9.2
  - jruby-18mode
  - jruby-19mode
  - jruby-head
jdk:
  - openjdk6
  - openjdk7
  - oraclejdk7
gemfile:
  - Gemfile
  - gemfiles/rails4.gemfile
  - gemfiles/rails31.gemfile
  - gemfiles/rails32.gemfile
matrix:
  exclude:
    - rvm: 1.9.2
      jdk: openjdk6
    - rvm: 1.9.2
      jdk: openjdk7
    - rvm: 1.9.2
      jdk: oraclejdk7
```

The shorthand exclusion also works.  The following is an example of excluding all matrix indices which have `rvm: 2.0.0` and `gemfile: Gemfile` no matter what other variables exist.

```yaml
matrix:
  exclude:
    - rvm: 2.0.0
      gemfile: Gemfile
```

### Inclusion

See example for [include and allow failures](https://github.com/sinatra/sinatra/blob/master/.travis.yml).

```yaml
matrix:
  exclude:
    - { rvm: 2.0.0, gemfile: Gemfile }
  include:
    - rvm: 2.0.0
```

Inclusion adds on to the exclusion filter to be combined.  The example above shows an exclude for `rvm: 2.0.0` and `gemfile: Gemfile`.  However, the include states `rvm: 2.0.0`.  This means it will run only `rvm: 2.0.0` matrices except for when `gemfile: Gemfile`.  Put another way it can be thought of as the following groovy filter.

```groovy
!(rvm == "2.0.0" && gemfile == "Gemfile") && (rvm == "2.0.0")
```

A thorough explanation and example is provided in [this comment](https://github.com/samrocketman/jervis/issues/7#issuecomment-67784742) and [this comment](https://github.com/samrocketman/jervis/issues/7#issuecomment-67785350) of issue #7.

### Allow failures

[`allow_failures`](http://improveandrepeat.com/2014/01/travis-ci-and-allowed-failures/) has not been implemented in the matrix build plugin.  There is an [open feature request](https://issues.jenkins-ci.org/browse/JENKINS-26188) hoping to address this.

# Android

For [Android projects](http://docs.travis-ci.com/user/languages/android/), `env` and `jdk` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# C

For [C projects](http://docs.travis-ci.com/user/languages/c/), `env` and `compiler` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### compiler

Testing against two compilers will create (at least) 2 rows in your build matrix. e.g.

```
compiler:
  - clang
  - gcc
```

# C++

For [C++ projects](http://docs.travis-ci.com/user/languages/cpp/), `env` and `compiler` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### compiler

Testing against two compilers will create (at least) 2 rows in your build matrix. e.g.

```
compiler:
  - clang
  - gcc
```

# Clojure

For [Clojure projects](http://docs.travis-ci.com/user/languages/clojure/), `env`, `lein`, and `jdk` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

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

For [D projects](http://docs.travis-ci.com/user/languages/d/), `env` and `d` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# Erlang

For [Erlang projects](http://docs.travis-ci.com/user/languages/erlang/), `env` and `otp_release` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# F Sharp (F#)

[F# projects](http://docs.travis-ci.com/user/languages/csharp/) do not appear to have a matrix build currently.

# Go

For [Go projects](http://docs.travis-ci.com/user/languages/go/), `env` and `go` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# Groovy

For [Groovy projects](http://docs.travis-ci.com/user/languages/groovy/), `env` and `jdk` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# Haskell

For [Haskell projects](http://docs.travis-ci.com/user/languages/haskell/), `env` and `ghc` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# Java

For [Java projects](http://docs.travis-ci.com/user/languages/java/), `env` and `jdk` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# JavaScript (with Node.js)

For [JavaScript/Node.js projects](http://docs.travis-ci.com/user/languages/javascript-with-nodejs/), `env` and `node_js` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# Julia

For [Julia projects](http://docs.travis-ci.com/user/languages/julia/), `env` and `julia` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# Objective-C

For [Objective-C projects](http://docs.travis-ci.com/user/languages/objective-c/), `env`, `rvm`, `gemfile`, `xcode_sdk`, and `xcode_scheme` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### rvm

[RVM](https://rvm.io/) is what supports multiple versions of Ruby in Jervis.

```yaml
language: ruby
rvm:
  - 1.9.3
  - jruby-18mode # JRuby in 1.8 mode
  - jruby-19mode # JRuby in 1.9 mode
  - rbx-2.1.1
  - 1.8.7
```

Will execute at least five matrix builds.  One for each version of ruby [known to RVM](https://rvm.io/rubies/list).  If a version of ruby is not installed then it will be installed automatically.

### gemfile

Ruby can be built against multiple Gemfiles.  It is useful to do this to test multiple versions of dependencies for your project (for example multiple rails versions).

```yaml
language: ruby
gemfile:
  - Gemfile
  - gemfiles/rails4.gemfile
  - gemfiles/rails31.gemfile
  - gemfiles/rails32.gemfile
```

Will execute at least four matrix builds.

# Perl

For [Perl projects](http://docs.travis-ci.com/user/languages/perl/), `env` and `perl` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# PHP

For [PHP projects](http://docs.travis-ci.com/user/languages/php/), `env` and `php` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

# Python

For [Python projects](http://docs.travis-ci.com/user/languages/python/), `env` and `python` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### python

[Virtualenv](https://virtualenv.pypa.io/en/latest/) is what supports multiple versions of Python.  By default builds will be run with Python 2.7.  You can specify a version of Python using the `python` key in `.jervis.yml`.

```yaml
python: "3.2"
```

To build against multiple versions of Python in a matrix build use a list.

```yaml
python:
  - "2.6"
  - "2.7"
```

# Ruby

For [Ruby projects](http://docs.travis-ci.com/user/languages/ruby/), `env`, `rvm`, `gemfile`, and `jdk` can be given as arrays to construct a build matrix.

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### rvm

[RVM](https://rvm.io/) is what supports multiple versions of Ruby in Jervis.

```yaml
language: ruby
rvm:
  - 1.9.3
  - jruby-18mode # JRuby in 1.8 mode
  - jruby-19mode # JRuby in 1.9 mode
  - rbx-2.1.1
  - 1.8.7
```

Will execute at least five matrix builds.  One for each version of ruby [known to RVM](https://rvm.io/rubies/list).  If a version of ruby is not installed then it will be installed automatically.

### gemfile

Ruby can be built against multiple Gemfiles.  It is useful to do this to test multiple versions of dependencies for your project (for example multiple rails versions).

```yaml
language: ruby
gemfile:
  - Gemfile
  - gemfiles/rails4.gemfile
  - gemfiles/rails31.gemfile
  - gemfiles/rails32.gemfile
```

Will execute at least four matrix builds.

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

### env

[Matrix Variables](http://docs.travis-ci.com/user/environment-variables/#Matrix-Variables) create one axis of matrix per field in the array.

```
env:
  - FOO=foo BAR=bar
  - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo` and `BAR=bar` set.  The second run will have `FOO=bar` and `BAR=foo`.  Global and matrix values can be defined.  Global variables are set for all matrix runs.

```
env:
  global:
    - FOOBAR=foobar
  matrix:
    - FOO=foo BAR=bar
    - FOO=bar BAR=foo
```

Will execute at least two matrix builds.  The first run will have `FOO=foo`, `BAR=bar`, and `FOOBAR=foobar` set.  The second run will have `FOO=bar`, `BAR=foo`, and `FOOBAR=foobar` set.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# Visual Basic

[Visual Basic projects](http://docs.travis-ci.com/user/languages/csharp/) do not appear to have a matrix build currently.