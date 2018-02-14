# About Developing Jervis

This document outlines how I develop Jervis.

* I use `vim` to edit files but any text editor or IDE will do.
* `groovyConsole` is used to import and interactively play with Groovy classes.  To launch it execute `./gradlew console`.  Herein called the [Groovy console][groovyconsole].
* Review the [jervis-api documentation][jervis-api].  jervis-api documentation is provided for each Maven Central release of Jervis.
* Each jervis-api documentation page provides a `Sample Usage` section which gives an example for how to import and interact with that class in the Groovy console.
* [Jervis exceptions][jervis-api-exceptions] are intentionally [written in Java][src-exceptions] due to a bug tracked by Jervis issue #82][#82].  Exceptions should continue to be written in Java and not Groovy.

Other than the main Groovy and Java source code, this repository provides examples of [Job DSL plugin][job-dsl] scripts and [Pipeline shared library][pipeline-lib] scripts.

* Job DSL scripts - scripts available in [`jobs/`](https://github.com/samrocketman/jervis/tree/master/jobs) and [`resources/`](https://github.com/samrocketman/jervis/tree/master/resources) directory.
* Pipeline global shared library scripts - scripts available in [`resources/`](https://github.com/samrocketman/jervis/tree/master/resources) and [`vars/`](https://github.com/samrocketman/jervis/tree/master/vars) directory.

# Background: JDK and Groovy support

Jervis needs to support compiling across multiple versions of Groovy and support multiple versions of JVM.  Mainly because Jenkins supports a wide array of these versions over time.  This requirement allows Jervis to support a wide array of Jenkins versions.

Jervis supports JDK 7 and JDK 8.  Jervis supports all stable versions of Groovy between Groovy 1.8.9 and Groovy 2.4.X.  JDK 6 is not supported in any version of Jervis.

Java Virtual Machine (JVM) versions supported by Jenkins.

- JDK 7 is supported on Jenkins versions prior to 2.54.
- Jenkins 2.54 and later [requires JDK 8][jenkins-java-8].

Groovy versions supported by Jenkins.

| Embedded Groovy | By Jenkins version |
| --- | --- |
| Groovy 1.8.9 | Jenkins 1.x |
| Groovy 2.4.6 | Jenkins 2.0+ |
| Groovy 2.4.8 | Jenkins 2.47+ |
| Groovy 2.4.11 | Jenkins 2.61+ |

In general, Jervis is [regularly tested][travis-yml] with Groovy 1.8.9, latest stable major Groovy version used by Jenkins weekly, and the next release of Groovy in order to lead support for next revisions of Groovy which may be included by Jenkins in the future.

# Prerequisites

Oracle Java JDK 8 is recommended but any flavor of OpenJDK 8 is also supported.  No other prerequisites are required.  [Gradle wrapper][gradlew] self bootstraps all necessary dependencies.

# Build Jervis

Run unit tests and package up the library jars.  This step will automatically assemble dependencies.  Though, `./gradlew assemble` can be used to only download dependencies and do nothing else.

    ./gradlew clean check Jar

To only run unit tests then simply run `./gradlew clean check`.  The version of Groovy used to build Jervis can be customized via the `GROOVY_VERSION` environment variable.

    export GROOVY_VERSION='2.0.8'
    ./gradlew clean check Jar

Jervis supports building in all stable Groovy versions since Groovy 1.8.9.

# Generate API documentation

Sometimes a local development copy of jervis-api documentation is desirable.

    ./gradlew groovydoc

Open `./build/docs/groovydoc/index.html` in a web browser to view the documentation.  Different styled documentation will be generated depending on the version of Groovy defined in the `GROOVY_VERSION` environment variable.

# Generate code coverage reports

Code coverage reports provide analytics on how much code is covered by unit tests.  Jervis has much higher than 100% code coverage because unit tests are covering all desired behavior and not just number of lines covered by tests.

The reporting tool used is [Cobertura][cobertura].  Unfortunately, [due to a bug in cobertura tracked by Jervis issue #39][#39], Cobertura is not able to accurately report Groovy code coverage in Groovy 2.1.0 and later.  In order to accurately generate code coverage reports, Groovy 1.8.9 is recommended.

    GROOVY_VERSION='1.8.9' ./gradlew clean cobertura

The generated report can be read by opening `./build/reports/cobertura/index.html` in a web browser.

# Integrating with Jenkins

Jervis development can be built in Jenkins which is configured to use Jervis.  Refer to the [`.travis.yml` file][travis-yml] which is the Jervis build script.

* Unit test reports are collected from `./build/test-results/*.xml`.
* Cobertura coverage report is collected from `./build/reports/cobertura/coverage.xml`.
* Build artifacts are collected from `./build/libs/*.jar`.

[jervis-api]: http://sam.gleske.net/jervis-api/
[jervis-api-exceptions]: http://sam.gleske.net/jervis-api/1.0/net/gleske/jervis/exceptions/package-summary.html
[gradlew]: https://docs.gradle.org/current/userguide/gradle_wrapper.html
[groovyconsole]: http://groovy-lang.org/groovyconsole.html
[cobertura]: http://cobertura.github.io/cobertura/
[#39]: https://github.com/samrocketman/jervis/issues/39
[src-exceptions]: https://github.com/samrocketman/jervis/tree/master/src/main/groovy/net/gleske/jervis/exceptions
[#82]: https://github.com/samrocketman/jervis/issues/82
[travis-yml]: https://github.com/samrocketman/jervis/blob/master/.travis.yml
[jenkins-java-8]: https://jenkins.io/blog/2017/04/10/jenkins-has-upgraded-to-java-8/
[job-dsl]: https://plugins.jenkins.io/job-dsl
[pipeline-lib]: https://jenkins.io/doc/book/pipeline/shared-libraries/