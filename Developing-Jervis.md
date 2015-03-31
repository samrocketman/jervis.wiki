# About Developing Jervis

This document outlines how I develop Jervis.  I use `vim` as my IDE.  To test
out classes interactively I'll use the `groovyConsole` when the working
directory is `src/main/groovy` relative to the root of the repository.  When
opening `groovyConsole` it adds the current working directory to the classpath.
This allows me to import Jervis classes and run `Sample Usage` code from the
groovydoc documentation.

# Building Jervis

## Dependencies

Groovy and Gradle must be installed.  Here are some of my system components.  It is recommended to use [gvm][gvm] to have run `groovyConsole` in other versions of groovy.

* KUbuntu 14.04 Linux
* Gradle 2.2.1 (when using the `gradlew` script)
* Groovy 1.8.6 system groovy (when using `groovyConsole`)
* OpenJDK Runtime Environment (IcedTea 2.5.4) (7u75-2.5.4-1~trusty1)

Installing prerequisites on KUbuntu.

    sudo apt-get install gradle groovy openjdk-7-jdk


## Build

Assemble dependencies.

    ./gradlew assemble

Run unit tests.

    ./gradlew check

Create a `jervis.jar` (only useful if using Jervis as a library class for your
own development).

    ./gradlew build

Generate Jervis API documentation.  See the documentation in
`build/docs/groovydoc/`.

    ./gradlew groovydoc

Generate a test coverage report.  See the report in `build/reports/cobertura`.

    ./gradlew cobertura

Test against another version of groovy.

    GROOVY_VERSION="2.2.2" ./gradlew check

[gvm]: http://gvmtool.net/