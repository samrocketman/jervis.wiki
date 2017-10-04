# User Guide

Welcome to the User Guide.

# Audience

End users who would be using Jervis in [Jenkins pipelines][pipelines] to build
and deliver their projects using Jenkins.

# Minimal syntax

A minimal requirement is to have a file named `.jervis.yml` or [Travis CI
`.travis.yml`][travis-gs].  If both exist, then `.jervis.yml` will be
prioritized.  The minimal YAML file is to specify the language of your project.

```yaml
language: java
```

To learn more about additional options for controlling a build and about the
syntax of `.jervis.yml` refer to [[Build overview]].




[pipelines]: https://jenkins.io/doc/book/pipeline/
[travis-gs]: https://docs.travis-ci.com/user/getting-started/
