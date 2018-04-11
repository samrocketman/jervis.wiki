Publishing the results of a build could be a number of different types of artifacts.  The settings for collecting results are grouped under `jenkins` > `collect` in the YAML.

Currently, the existing supported results collected are:

- `artifacts` - Binary artifacts.
- `junit` - Java unit test reports (or junit-compatible XML).
- `cobertura` - cobertura code coverage results.

There is a short and long format for publishing results.  The following is example YAML of short format for publishing results.

```yaml
jenkins:
  collect:
    artifacts: 'file file pattern'
    junit: 'file pattern to JUnit XML'
    cobertura: 'path to coverage.xml'
```

# Collect artifacts

Short form example:

```yaml
jenkins:
  collect:
    artifacts: 'build/libs/*.jar'
```

The short form assumes defaults from the long form YAML.  The following is the long form example including defaults for each value when the short form is used.

```yaml
jenkins:
  collect:
    artifacts:
      path: 'build/libs/*.jar'
      excludes: ''
      allowEmptyArchive: false
      caseSensitive: true
      defaultExcludes: true
```

The options are documented in the Jenkins source code in the following places.

- [artifacts `path`][artifacts-path].
- [artifacts `excludes`][artifacts-excludes].
- [artifacts `allowEmptyArchive`][artifacts-allowEmptyArchive].
- [artifacts `caseSensitive`][artifacts-caseSensitive].
- [artifacts `defaultExcludes`][artifacts-defaultExcludes].

[artifacts-defaultExcludes]: https://github.com/jenkinsci/jenkins/blob/master/core/src/main/resources/hudson/tasks/ArtifactArchiver/help-defaultExcludes.properties
[artifacts-caseSensitive]: https://github.com/jenkinsci/jenkins/blob/master/core/src/main/resources/hudson/tasks/ArtifactArchiver/help-caseSensitive.html
[artifacts-allowEmptyArchive]: https://github.com/jenkinsci/jenkins/blob/master/core/src/main/resources/hudson/tasks/ArtifactArchiver/help-allowEmptyArchive.html
[artifacts-excludes]: https://github.com/jenkinsci/jenkins/blob/master/core/src/main/resources/hudson/tasks/ArtifactArchiver/help-excludes.html
[artifacts-path]: https://github.com/jenkinsci/jenkins/blob/master/core/src/main/resources/hudson/tasks/ArtifactArchiver/help-artifacts.html

# Collect JUnit reports

Short form example:

```yaml
jenkins:
  collect:
    junit: 'build/test-results/*.xml'
```

Customize behavior using the long form.  The following has defaults defined for the short form:

```yaml
jenkins:
  collect:
    junit:
      path: 'build/test-results/*.xml'
      allowEmptyResults: false
      healthScaleFactor: 1.0
      keepLongStdio: false
```

The options are documented in the Jenkins source code in the following places.

- [junit `path`][junit-path].
- [junit `allowEmptyResults`][junit-allowEmptyResults].
- [junit `healthScaleFactor`][junit-healthScaleFactor].
- [junit `keepLongStdio`][junit-keepLongStdio].

[junit-path]: https://github.com/jenkinsci/junit-plugin/blob/master/src/main/resources/hudson/tasks/junit/JUnitResultArchiver/help.html
[junit-allowEmptyResults]: https://github.com/jenkinsci/junit-plugin/blob/master/src/main/resources/hudson/tasks/junit/JUnitResultArchiver/help-allowEmptyResults.html
[junit-healthScaleFactor]: https://github.com/jenkinsci/junit-plugin/blob/master/src/main/resources/hudson/tasks/junit/JUnitResultArchiver/help-healthScaleFactor.html
[junit-keepLongStdio]: https://github.com/jenkinsci/junit-plugin/blob/master/src/main/resources/hudson/tasks/junit/JUnitResultArchiver/help-keepLongStdio.html

# Collect Cobertura coverage reports

Short form example:

```yaml
jenkins:
  collect:
    cobertura: 'build/reports/cobertura/coverage.xml'
```

Customize behavior using the long form.  The following has defaults defined for the short form:

```yaml
jenkins:
  collect:
    cobertura:
      path: 'build/reports/cobertura/coverage.xml'
      autoUpdateHealth: false
      autoUpdateStability: false
      failUnhealthy: false
      failUnstable: false
      maxNumberOfBuilds: 0
      onlyStable: false
      sourceEncoding: 'ASCII'
      zoomCoverageChart: false
```

The options are documented in the Jenkins source code in the following places.

- [cobertura `path`][cobertura-path].
- [cobertura `autoUpdateHealth`][cobertura-autoUpdateHealth].
- [cobetura `autoUpdateStability`][cobertura-autoUpdateStability].
- [cobertura `failUnhealthy`][cobertura-failUnhealthy].
- [cobertura `failUnstable`][cobertura-failUnstable].
- [cobertura `maxNumberOfBuilds`][cobertura-maxNumberOfBuilds].
- [cobertura `onlyStable`][cobertura-onlyStable].
- [cobertura `sourceEncoding`][cobertura-sourceEncoding].
- [cobertura `zoomCoverageChart`][cobertura-zoomCoverageChart].

[cobertura-path]: 
[cobertura-autoUpdateHealth]: 
[cobertura-autoUpdateStability]: 
[cobertura-failUnhealthy]: 
[cobertura-failUnstable]: 
[cobertura-maxNumberOfBuilds]: 
[cobertura-onlyStable]: 
[cobertura-sourceEncoding]: 
[cobertura-zoomCoverageChart]: 