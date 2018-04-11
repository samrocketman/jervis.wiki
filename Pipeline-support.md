Since Jervis 1.0, pipeline support was added.  Since Jervis 1.1, pipeline support is a first class citizen.

Jervis runs by default within a pipeline environment.  Jervis will automatically run your pipeline if the following are defined in a repository.

- `.jervis.yml` and `Jenkinsfile` exist in the root of the repository.  Jervis will automatically run the `Jenkinsfile` after performing a build.
- `.jervis.yml` contains a YAML key with the following value.  Jervis will build within a pipeline and then execute the Jenkinsfile defined in a custom location.
  ```yaml
  jenkins:
    pipeline_jenkinsfile: 'custom/path/to/Jenkinsfile'
  ```

