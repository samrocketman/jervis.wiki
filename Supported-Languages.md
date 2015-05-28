The supported languages for generating lifecycles is listed in the `lifecycles.json` file.  Here's the [lifecycles.json for the master branch](https://github.com/samrocketman/jervis/blob/master/src/main/resources/lifecycles.json).  Initial wishlist of supported languages is `groovy`, `java`, `ruby`, and `python`.  Here is a [list of languages supported by Travis CI](http://docs.travis-ci.com/user/getting-started/).

* [Groovy](#groovy)
* [Java](#java)
* [Python](#python)
* [Ruby](#ruby)

# Groovy

The most basic `.jervis.yml` file for a Groovy project will have the following contents.

```yaml
language: groovy
```

If you need to override one of the steps then you can do so in the following manner.

```yaml
language: groovy
install: true
script: ./build.sh
```

By using `true` to override a step it will effectively skip that step by executing `/bin/true`.

Jervis will then detect the following build tools in order.

### Gradle wrapper

If your project has a `gradlew` file in the root of the repository then Jervis will run the following `install` command to install dependencies.

```yaml
install: ./gradlew assemble
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: ./gradlew check
```

If Jervis doesn't have a `gradlew` file then it will fall back to checking for Gradle.

### Gradle

If your project has a `build.gradle` file in the root of the repository then Jervis will run the following `install` command to install dependencies.

```yaml
install: gradle assemble
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: gradle check
```

If Jervis doesn't have a `build.gradle` file then it will fall back to checking for Maven.

### Maven

If your project has a `pom.xml` file in the root of the repository then Jervis will run the following `install` command to install dependencies.

```yaml
install: mvn install -DskipTests=true
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: mvn test
```

If Jervis doesn't have a `pom.xml` file then it will fall back to generating a script for Ant.

### Ant

Ant has no standard way of installing dependencies.  Therefore, there is no default `install` command defined.  However, you can define one yourself.  For example,

```yaml
install: ant deps
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: ant test
```

### Build matrix

See [Groovy build matrix](Matrix-job-support#groovy).  See also [matrix exclusion](Matrix-job-support#matrix-exclusion).

# Java

The most basic `.jervis.yml` file for a Java project will have the following contents.

```yaml
language: java
```

If you need to override one of the steps then you can do so in the following manner.

```yaml
language: java
install: true
script: ./build.sh
```

By using `true` to override a step it will effectively skip that step by executing `/bin/true`.

Jervis will then detect the following build tools in order.

### Gradle wrapper

If your project has a `gradlew` file in the root of the repository then Jervis will run the following `install` command to install dependencies.

```yaml
install: ./gradlew assemble
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: ./gradlew check
```

If Jervis doesn't have a `gradlew` file then it will fall back to checking for Gradle.

### Gradle

If your project has a `build.gradle` file in the root of the repository then Jervis will run the following `install` command to install dependencies.

```yaml
install: gradle assemble
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: gradle check
```

If Jervis doesn't have a `build.gradle` file then it will fall back to checking for Maven.

### Maven

If your project has a `pom.xml` file in the root of the repository then Jervis will run the following `install` command to install dependencies.

```yaml
install: mvn install -DskipTests=true
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: mvn test
```

If Jervis doesn't have a `pom.xml` file then it will fall back to generating a script for Ant.

### Ant

Ant has no standard way of installing dependencies.  Therefore, there is no default `install` command defined.  However, you can define one yourself.  For example,

```yaml
install: ant deps
```

Jervis will execute the following `script` command to run unit tests.

```yaml
script: ant test
```

### Build matrix

See [Java build matrix](Matrix-job-support#java).  See also [matrix exclusion](Matrix-job-support#matrix-exclusion).

# Python

Todo... [see issue #12](https://github.com/samrocketman/jervis/issues/12).

### Build matrix

See [Python build matrix](Matrix-job-support#python).  See also [matrix exclusion](Matrix-job-support#matrix-exclusion).

# Ruby

Todo... [see issue #10](https://github.com/samrocketman/jervis/issues/10).

### Build matrix

See [Ruby build matrix](Matrix-job-support#ruby).  See also [matrix exclusion](Matrix-job-support#matrix-exclusion).
