# Generic format

This is the general description of the supported language format listing default commands.  This will be used to generate default commands depending on the language and files detected in the repository.

```json
{
    "language": {
        "defaultKey": "somekey",
        "somekey": {
            "fileExistsCondition": ["/root/path", "somefile"],
            "fallbackKey": "some other key",
            "before_install": "some command",
            "install": "some command",
            "before_script": "some command",
            "script": "some command",
            "after_success": "some command",
            "after_failure": "some command",
            "after_script": "some command",
        },
        "some other key": {
            "fileExistsCondition": ["/root/path", "somefile"],
        }
    }
}
```

* `language` - is the language that the commands are set up for.  e.g. `groovy`, `python`, `ruby`, `java`, etc.  The language is the root key of the object and will be used to look up default commands for all of the different command generation cases.  The following keys fall under the language.  **Validation:** This key is required.
  * `defaultKey` - This is the default key which will be used to look up the default commands to be generated.  **Validation:** This key is required.  The value of this key *must* exist as another key in the same level as this key.
  * `somekey` - This key is one or more keys in which will, by convention, be named after the build tool the commands are related to.  e.g. `gradle`, `ant`, `maven`, etc.  The sub-keys are related to the [Travis Build Lifecycle](http://docs.travis-ci.com/user/build-configuration/#Build-Lifecycle).  **Validation:** This key is required if it is referenced by any other keys (i.e. referenced by `defaultKey` or `fallbackKey`).
    * `fileExistsCondition` - This contains a list with only two elements.  The first element is a folder path relative to the root of the git repository.  The second element is the name of a file to check for existence.  If the file exists then it uses the default commands in this parent key.  **Validation**: The first character of the first element must always be a `/`.  The length of this list must always be `2`.

# A more specific formatted example

Here's an example of our supported language key when we're supporting just the `groovy` language based on ["Building a Groovy project" Travis CI Documentation](http://docs.travis-ci.com/user/languages/groovy/).

```json
{
    "groovy": {
        "defaultKey": "gradle",
        "gradle": {
            "fileExistsCondition": ["/", "build.gradle"],
            "fallbackKey": "maven",
            "before_install": "",
            "install": "gradle assemble",
            "before_script": "",
            "script": "gradle check",
            "after_success": "",
            "after_failure": "",
            "after_script": "",
        },
        "maven": {
            "fileExistsCondition": ["/", "pom.xml"],
            "fallbackKey": "ant",
            "install": "mvn install -DskipTests=true",
            "script": "mvn test",
        },
        "ant": {
            "fileExistsCondition": ["/", "pom.xml"],
            "install": "mvn install -DskipTests=true",
            "script": "mvn test",
        }
    }
}
```

If `readFile(/somefile)` is used then it should read the file from the filesystem relative to the root of the repository.  That logic would look something like this...

```groovy
x="readFile(/path/to/file.sh)"
if (x[0..8] == 'readFile(') {
    println "Read the file ${x[9..-2]}"
}
else {
    println "Handle the string as a script on a single line."
}
```