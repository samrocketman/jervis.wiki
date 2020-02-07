# Pipeline support and enhancements

Jervis provides an easy means to build on Jenkins quickly.  However, it also
provides the ability to run Jenkinsfile syntax directly after YAML is processed.

Jervis runs by default within a pipeline environment.  Jervis will automatically
run your pipeline if the following are defined in a repository.

- `.jervis.yml` and `Jenkinsfile` exist in the root of the repository.  Jervis
  will automatically run the `Jenkinsfile` after performing a build.
- `.jervis.yml` contains a YAML key with the following value.  Jervis will build
  within a pipeline and then execute the Jenkinsfile defined in a custom
  location.
  ```yaml
  jenkins:
    pipeline_jenkinsfile: 'custom/path/to/Jenkinsfile'
  ```

# Extending native pipeline functionality

Jervis provides several user-friendly steps which can be used to provide
additional logic and filtering for Jenkins pipelines.

Documentation by steps:

- [`getMatrixAxes()`](#getMatrixAxes-step)
- [`hasGlobalVar`](#hasGlobalVar-step)

### getMatrixAxes step

This step is described in a [Jenkins community blog post][jenkins-blog].  This
step allows you to define a list of matrix axes and generate a list of matrix
combinations that you can choose to execute in serial or parallel.  This step
merely returns a list of the combinations so you can do with it what you want.

**Usage Example**: Executing matrix axes in parallel.

```groovy
// you can add more axes and this will still work
Map matrix_axes = [
    PLATFORM: ['linux', 'windows', 'mac'],
    JAVA: ['openjdk8', 'openjdk10', 'openjdk11'],
    BROWSER: ['firefox', 'chrome', 'safari', 'edge']
]

List axes = getMatrixAxes(matrix_axes) { Map axis ->
    !(axis['BROWSER'] == 'safari' && axis['PLATFORM'] == 'linux') &&
    !(axis['BROWSER'] == 'edge' && axis['PLATFORM'] != 'windows')
}

for(int i = 0; i < axes.size(); i++) {
    // convert the Axis into valid values for withEnv step
    Map axis = axes[i]
    List axisEnv = axis.collect { k, v ->
        "${k}=${v}"
    }
    // let's say you have diverse agents among Windows, Mac and Linux all of
    // which have proper labels for their platform and what browsers are
    // available on those agents.
    String nodeLabel = "os:${axis['PLATFORM']} && browser:${axis['BROWSER']}"
    tasks[axisEnv.join(', ')] = { ->
        node(nodeLabel) {
            withEnv(axisEnv) {
                stage("Build") {
                    echo nodeLabel
                    sh 'echo Do Build for ${PLATFORM} - ${BROWSER}'
                }
                stage("Test") {
                    echo nodeLabel
                    sh 'echo Do Build for ${PLATFORM} - ${BROWSER}'
                }
            }
        }
    }
}

stage("Matrix builds") {
    parallel(tasks)
}
```

You can also optionally surface a prompt only when a build occurs manually so
that the user can choose to customize the matrix axes.  To do this, you'll rely
on another step provided by Jervis called `isBuilding()`.

```groovy
List axes = getMatrixAxes(matrix_axes, user_prompt: isBuilding('manually')) { Map axis ->
    !(axis['BROWSER'] == 'safari' && axis['PLATFORM'] == 'linux') &&
    !(axis['BROWSER'] == 'edge' && axis['PLATFORM'] != 'windows')
}
```

[jenkins-blog]: https://jenkins.io/blog/2019/12/02/matrix-building-with-scripted-pipeline/

### hasGlobalVar step

Allows you to check if a global variable is available provided by a shared
library in Jenkins pipelines.  This allows you gracefully handle a missing step
and not use it if it isn't available.  The default behavior in Jenkins is to
fail a pipeline when you use a step that doesn't exist so this step allows you
to program around this limitation.

**Usage Example**: check if a step exists before attempting to use it.

```groovy
if(hasGlobalVar('someSharedLibraryStep')) {
    // the step exists so you can use it.
    someSharedLibraryStep()
} else {
    // you can fall back to doing something else if the step doesn't exist.
}
```
