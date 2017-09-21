Jenkins allows pinning jobs to specific nodes [using labels](https://wiki.jenkins-ci.org/display/JENKINS/Distributed+builds#Distributedbuilds-Nodelabelsforagents).

Labels are automatically generated using Jervis based on the `.jervis.yml` in the [example Job DSL script](https://github.com/samrocketman/jervis/blob/master/jobs/firstjob_dsl.groovy) by calling `generator.getLabels()`.  This is documented in the [Jervis API documentation](http://sam.gleske.net/jervis-api/0.10/net/gleske/jervis/lang/lifecycleGenerator.html#getLabels()).

Here's an example on the [platforms.json](https://github.com/samrocketman/jervis/blob/master/src/main/resources/platforms.json), [lifecycles.json](https://github.com/samrocketman/jervis/blob/master/src/main/resources/lifecycles.json), and [toolchains.json](https://github.com/samrocketman/jervis/blob/master/src/main/resources/toolchains.json) files.  The following is a `.jervis.yml` file for a ruby project.

```yaml
language: ruby
```

It will generate the following Jenkins node label expression when `generator.getLabels()` is called.

```
stable && docker && ubuntu1404 && sudo && language:ruby && gemfile && env && rvm && jdk
```

# Labels for additional toolchains

Sometimes a `.jervis.yml` file will list [additional toolchains](https://github.com/samrocketman/jervis/wiki/Supported-Tools#additional-toolchains) beyond the scope of the toolchains for a given language.  This is typical for large projects which contain multiple languages.  The following `.jervis.yml`,

```yaml
language: ruby
node_js: "0.10"
```

will generate the following label expression when `generator.getLabels()` is called.

```
stable && docker && ubuntu1404 && sudo && language:ruby && gemfile && env && rvm && jdk && node_js
```

# Defining custom additional labels

There may be a case where additional labels need to be identified for a given project on top of all of the other generated labels.  This may be to pin a project to a node which has a custom label set for it.  The following `.jervis.yml` file,

```yaml
language: ruby
jenkins:
  additional_labels: "us-east"
```

will generate the following label expression when `generator.getLabels()` is called.

```
stable && docker && ubuntu1404 && sudo && language:ruby && gemfile && env && rvm && jdk && us-east
```

The `.jervis.yml` file can even define a list of additional labels.

```yaml
language: ruby
jenkins:
  additional_labels:
    - "openstack"
    - "us-east"
```

which generates the following label expression.

```
stable && docker && ubuntu1404 && sudo && language:ruby && gemfile && env && rvm && jdk && openstack && us-east
```