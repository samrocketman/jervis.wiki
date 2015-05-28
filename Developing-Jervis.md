# About Developing Jervis

This document outlines how I develop Jervis.  I use `vim` as my IDE.  To test
out classes interactively I'll use the `groovyConsole` when the working
directory is `src/main/groovy` relative to the root of the repository.  When
opening `groovyConsole` it adds the current working directory to the classpath.
This allows me to import Jervis classes and run `Sample Usage` code from the
groovydoc documentation.

# Building Jervis

## Dependencies

Groovy and Gradle must be installed.  Here are some of my system components.

* KUbuntu 14.04 Linux
* Gradle 2.2.1 (when using the `gradlew` script)
* Groovy 1.8.9 (when using `groovyConsole`)
* OpenJDK Runtime Environment (IcedTea 2.5.4) (7u75-2.5.4-1~trusty1)

It is recommended to use [gvm][gvm] to run `groovyConsole` in other versions of groovy.

Installing prerequisites on KUbuntu.

    sudo apt-get install gradle groovy openjdk-7-jdk
    curl -s get.gvmtool.net > /tmp/gvm-install.sh
    #analyze /tmp/gvm-install.sh to be sure it's not doing anything malicious
    bash < /tmp/gvm-install.sh
    source "${HOME}/.gvm/bin/gvm-init.sh"
    gvm install groovy 1.8.9
    #make groovy 1.8.9 the default
    gvm default groovy 1.8.9

To simplify loading groovy ensure you add the following to your `.bashrc` file.

    source "${HOME}/.gvm/bin/gvm-init.sh"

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