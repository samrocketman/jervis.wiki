# What is a matrix job?

The concept of a matrix job is to test multiple types of similar technologies
across different builds.  Matrix builds are independent of each other so are run
in parallel.  For example, one might want to build their project testing across
multiple versions of Java.  [Jervis tests against multiple versions of
Groovy][jervis-matrix].

- [Environment matrix](#environment-matrix) (also explains one dimensional
  matrix)
- [Multidimensional matrix builds](#multidimensional-matrix-builds) allow
  N-dimensional matrices to build across multiple technologies.
- [Matrix filtering](#matrix-filtering) filters specific matrix axes to be
  built.
  - [Filter by exclude](#filter-by-exclude) filters buildable matrix axes with
    exclude rules.
  - [Filter by include](#filter-by-include) filters buildable matrix axes with
    include rules.
- [Matrix support by language](#matrix-support-by-language) documents additional
  matrix building support provided by specific languages.

# Environment matrix

Every project type has available to it the `env` YAML key.  It's what [Jervis
uses][jervis-matrix] to test multiple versions of Groovy.  [Travis CI also
supports environment matrix][travis-env-matrix].  This allows launching similar
builds with different sets of environment variables.

A simple one dimentional matrix can be tested with a list in the `env` key.

```yaml
env:
  - ANIMAL=cat VEHICLE=bike_basket
  - ANIMAL=dog VEHICLE=car
```

Will execute two matrix builds in parallel.  The first build will have
environment variables `ANIMAL=cat` and `VEHICLE=bike_basket` set.  The other
build will have `ANIMAL=dog` and `VEHICLE=car`.  Each build is called a **matrix
axis**.

Sometimes, it is desireable to share environment variables across matrix axes.
The following syntax is also supported for the `env` key.  To run the same
matrix builds above but share an environment variable across all matrix axes,
the following syntax is support.

```yaml
env:
  global:
    - DRIVER=person
  matrix:
    - ANIMAL=cat VEHICLE=bike_basket
    - ANIMAL=dog VEHICLE=car
```

Will execute two matrix builds in parallel.  The first build will have
environment variables `ANIMAL=cat`, `VEHICLE=bike_basket`, and `DRIVER=person`
set.  The other build will have `ANIMAL=dog`, `VEHICLE=car`, and
`DRIVER=person`.  In this case, `DRIVER=person` is shared across all buildable
matrix axes.

# Multidimensional matrix builds

To build multidimensional matrices you need to define matrix builds across
multiple YAML keys.  For example, [Java](#java) supports matrix building for the
`env` and `jdk` YAML key.  Let's build a 2 dimensional matrix testing different
environment configurations testing across multiple Java JDKs.

```yaml
language: java
env:
  - DATABASE=mysql
  - DATABASE=postgres
  - DATABASE=sqlite
jdk:
  - openjdk7
  - openjdk8
```

The above will launch 6 matrix axis builds in parallel (a 2 dimensional 3x2
matrix) in order to test every possible combination.

Buildable matrix axes (6 builds in parallel):

- `env: DATABASE=mysql`, `jdk: openjdk7`
- `env: DATABASE=postgres`, `jdk: openjdk7`
- `env: DATABASE=sqlite`, `jdk: openjdk7`
- `env: DATABASE=mysql`, `jdk: openjdk8`
- `env: DATABASE=postgres`, `jdk: openjdk8`
- `env: DATABASE=sqlite`, `jdk: openjdk8`

A rule of thumb for calculating matrix building: for every YAML key which
supports matrix building is an additional dimension possible for matrix
building.  Mathematically multiply together the number of values in each
dimension to get the total possible builds run in parallel.

For example, the [Ruby](#ruby) language supports `env`, `rvm`, `gemfile`, and
`jdk`.  In Ruby, it's possible to have a 4 dimensional matrix build.

# Matrix filtering

With N-dimensional matrices in a build it is sometimes desirable to only build
some matrix axis combinations and not others.  Matrix filtering support allows
developers to build only the matrix axes they need.

There are two ways to filter matrix axes.  Filtering by include (whitelist) or
filtering by exclude (blacklist).  Filtering by include and exclude can be done
at the same time.  However, exclusion takes precedence over inclusion.  That is,
if an exclude filter matches a matrix axis then that axis _will not_ be built
regardless of include matching it.

### Filter by exclude

Take for example this 3 dimensional matrix in ruby (4x3x4 matrix with maximum 48
buildable axes).  In the following example, changing Java versions for MRI ruby
doesn't make sense because it is not Java based.  It should be excluded.  After
filtering there will only be 36 buildable axes.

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

Shorthand exclusion is also possible.  The following is an example of excluding
all matrix indices which have `rvm: 2.0.0` and `gemfile: Gemfile` no matter what
other matrix dimension exists.  The following filters down to 45 buildable
matrix axes.

```yaml
matrix:
  exclude:
    - rvm: 1.9.2
      gemfile: Gemfile
```

### Filter by include

See example for [include and allow failures](https://github.com/sinatra/sinatra/blob/master/.travis.yml).

```yaml
matrix:
  exclude:
    - gemfile: Gemfile
  include:
    - rvm: 1.9.2
```

Inclusion adds on to the exclusion filter to be combined.  The example above
shows an exclude for `rvm: 1.9.2` and `gemfile: Gemfile`.  However, the include
states `rvm: 1.9.2`.  This means it will run only `rvm: 1.9.2` matrices except
for when `gemfile: Gemfile`.  Put another way it can be thought of as the
following groovy filter.

```groovy
!(rvm == "2.0.0" && gemfile == "Gemfile") && (rvm == "2.0.0")
```

A thorough explanation and example is provided in [this comment][#7-c1] and
[this comment][#7-c2] of issue #7.


### Allow failures

[`allow_failures`][blog-allow-failures] has not been implemented in the matrix
build plugin.  There is an open feature request for matrixy project type
[JENKINS-26188][JENKINS-26188] hoping to address this.

As pipeline support for Jervis expands, setting an unstable result for a
[buildable axis][cbblog-unstable] will be researched as an allowed failure
rather than failing the whole pipeline.


# Matrix support by language

This document is to break down what matrix job support there is within Travis CI
so that a common convention or algorithm can be derived.  This would allow an
extensible format to be created for matrix job support similar to the lifecycles
file.  The format/convention will likely be included in the lifecycles file.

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

# Android

For [Android projects](http://docs.travis-ci.com/user/languages/android/), `env`
and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# C

For [C projects](http://docs.travis-ci.com/user/languages/c/), `env` and
`compiler` can be given as arrays to construct a build matrix.

### compiler

Testing against two compilers will create (at least) 2 rows in your build
matrix. e.g.

```
compiler:
  - clang
  - gcc
```

# C++

For [C++ projects](http://docs.travis-ci.com/user/languages/cpp/), `env` and
`compiler` can be given as arrays to construct a build matrix.

### compiler

Testing against two compilers will create (at least) 2 rows in your build
matrix. e.g.

```
compiler:
  - clang
  - gcc
```

# Clojure

For [Clojure projects](http://docs.travis-ci.com/user/languages/clojure/),
`env`, `lein`, and `jdk` can be given as arrays to construct a build matrix.

TODO: document research `lein` matrix support.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# C Sharp (C#)

[C# projects](http://docs.travis-ci.com/user/languages/csharp/) do not appear to
have a matrix build currently.

# D

For [D projects](http://docs.travis-ci.com/user/languages/d/), `env` and `d` can
be given as arrays to construct a build matrix.

TODO: document research `d` matrix support.

# Erlang

For [Erlang projects](http://docs.travis-ci.com/user/languages/erlang/), `env`
and `otp_release` can be given as arrays to construct a build matrix.

TODO: document research `otp_release` matrix support.

# F Sharp (F#)

[F# projects](http://docs.travis-ci.com/user/languages/csharp/) do not appear to
have a matrix build currently.

# Go

For [Go projects](http://docs.travis-ci.com/user/languages/go/), `env` and `go`
can be given as arrays to construct a build matrix.

TODO: document research `go` matrix support.

# Groovy

For [Groovy projects](http://docs.travis-ci.com/user/languages/groovy/), `env`
and `jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# Haskell

For [Haskell projects](http://docs.travis-ci.com/user/languages/haskell/), `env`
and `ghc` can be given as arrays to construct a build matrix.

TODO: document research `ghc` matrix support.

# Java

For [Java projects](http://docs.travis-ci.com/user/languages/java/), `env` and
`jdk` can be given as arrays to construct a build matrix.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# JavaScript (with Node.js)

For [JavaScript/Node.js projects][travis-js], `env` and `node_js` can be given
as arrays to construct a build matrix.

TODO: document research `node_js` matrix support.

[travis-js]: http://docs.travis-ci.com/user/languages/javascript-with-nodejs/

# Julia

For [Julia projects](http://docs.travis-ci.com/user/languages/julia/), `env` and
`julia` can be given as arrays to construct a build matrix.

TODO: document research `julia` matrix support.

# Objective-C

For [Objective-C projects][travis-obj-c], `env`, `rvm`, `gemfile`, `xcode_sdk`,
and `xcode_scheme` can be given as arrays to construct a build matrix.

TODO: document research `xcode_sdk` and `xcode_scheme` matrix support.

[travis-obj-c]: http://docs.travis-ci.com/user/languages/objective-c/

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

For [Perl projects](http://docs.travis-ci.com/user/languages/perl/), `env` and
`perl` can be given as arrays to construct a build matrix.

TODO: document research `perl` matrix support.

# PHP

For [PHP projects](http://docs.travis-ci.com/user/languages/php/), `env` and
`php` can be given as arrays to construct a build matrix.

TODO: document research `php` matrix support.

# Python

For [Python projects](http://docs.travis-ci.com/user/languages/python/), `env`
and `python` can be given as arrays to construct a build matrix.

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

For [Ruby projects](http://docs.travis-ci.com/user/languages/ruby/), `env`,
`rvm`, `gemfile`, and `jdk` can be given as arrays to construct a build matrix.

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

[Rust projects](http://docs.travis-ci.com/user/languages/rust/) do not appear to
have a matrix build currently.

# Scala

For [Scala projects](http://docs.travis-ci.com/user/languages/scala/), `env`,
`scala`, and `jdk` can be given as arrays to construct a build matrix.

TODO: document research `scala` matrix support.

### jdk

[Testing with multiple JDKs](http://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs).  To test against OpenJDK 7 and OpenJDK 6:

```
jdk:
  - openjdk7
  - openjdk6
```

# Visual Basic

[Visual Basic projects](http://docs.travis-ci.com/user/languages/csharp/) do not
appear to have a matrix build currently.

[#7-c1]: https://github.com/samrocketman/jervis/issues/7#issuecomment-67784742
[#7-c2]: https://github.com/samrocketman/jervis/issues/7#issuecomment-67785350
[JENKINS-26188]: https://issues.jenkins-ci.org/browse/JENKINS-26188
[blog-allow-failures]: http://improveandrepeat.com/2014/01/travis-ci-and-allowed-failures/
[cbblog-unstable]: https://support.cloudbees.com/hc/en-us/articles/218554077-How-to-set-current-build-result-in-Pipeline-
[jervis-matrix]: https://github.com/samrocketman/jervis/blob/master/.travis.yml
[travis-env-matrix]: https://docs.travis-ci.com/user/environment-variables/
