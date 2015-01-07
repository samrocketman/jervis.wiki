# Generic format

This is a specification for the `toolchains.json` file.

```json
{
    "toolchains": {
        "language": ["toolchain1","toolchain2"]
    },
    "toolchain1": {
        "default_ivalue": "tool",
        "tool": [
            "some bash command",
            "another bash command"
        ]
    },
    "toolchain2": {
        "tool": [
            "some tool command",
            "another line in the tool script"
        ],
        "*": "some ${jervis_toolchain_ivalue} command"
    }
}
```

TODO: write validation information

# A more specific toolchain example

```json
{
    "toolchains": {
        "groovy": ["env", "jdk"],
        "java": ["env", "jdk"],
        "python": ["env", "python"],
        "ruby": ["env", "rvm", "jdk"]
    },
    "compiler": {
        "gcc": [
            "export CXX=\"g++\"",
            "export CC=\"gcc\""
        ],
        "clang": [
            "export CXX=\"clang++\"",
            "export CC=\"clang\""
        ]
    },
    "env": {
        "*": [
            "export ${jervis_toolchain_ivalue}"
        ]
    },
    "jdk": {
        "default_ivalue": "openjdk7",
        "openjdk6": [
            "export JAVA_HOME=\"/usr/lib/jvm/java-6-openjdk-amd64/\"",
            "export PATH=\"${JAVA_HOME}/bin:${PATH}\"",
            "java -version"
        ],
        "openjdk7": [
            "export JAVA_HOME=\"/usr/lib/jvm/java-7-openjdk-amd64/\"",
            "export PATH=\"${JAVA_HOME}/bin:${PATH}\"",
            "java -version"
        ],
        "oraclejdk7": [
            "export JAVA_HOME=\"/opt/java-7-oraclejdk-amd64/\"",
            "export PATH=\"${JAVA_HOME}/bin:${PATH}\"",
            "java -version"
        ],
        "oraclejdk8": [
            "export JAVA_HOME=\"/opt/java-8-oraclejdk-amd64/\"",
            "export PATH=\"${JAVA_HOME}/bin:${PATH}\"",
            "java -version"
        ]
    },
    "python": {
        "default_ivalue": "2.7",
        "2.6": "",
        "2.7": "",
        "3.2": "",
        "3.3": "",
        "3.4": "",
        "pypy": "",
        "pypy3": ""
    },
    "rvm": {
        "default_ivalue": "1.9.3",
        "*": [
            "source \"$HOME/.rvm/scripts/rvm\"",
            "if ! rvm list | grep -q \"${jervis_toolchain_ivalue}\";then",
            "  rvm install \"${jervis_toolchain_ivalue}\"",
            "  rvm \"${jervis_toolchain_ivalue}\" do gem install bundler",
            "fi",
            "rvm use ${jervis_toolchain_ivalue}",
            "ruby --version"
        ]
    }
}
```

The `toolchains` key expresses which order in which different keys will be written out.  For instance, `"java": ["env","jdk"]` means that in the shell builder script first the `env` toolchain commands will be written out and then the `jdk` toolchain commands will be written out.  The `toolchains` key also determins what is a matrix builder.  If the toolchain in the yaml file only contains a single item then it is not a matrix build.  If the toolchain in the yaml file only contains multiple items then it is a matrix build job.

If `default_ivalue` key exists then the command will automatically be written out as if the user specified that version of the toolchain in their yaml file.  If the `default_ivalue` key does not exist and the user doesn't specify the toolchain in their yaml file then nothing will be written out.

As the user specifies toolchains in their yaml file keys inside of the toolchains.json will be looked up.  If the toolchain key does not exist then jervis will check if the `*` key exists.  If the `*` key exists then it will use that key for generating commands.  If the `*` key does not exist then it will simply not write out anything.

If you include the text `${jervis_toolchain_ivalue}` it will be interpolated with the index value of the toolchain being used.  For example, if the version of rvm in the yaml file is set to `2.1.5` then all instances of `${jervis_toolchain_ivalue}` will be replaced with `2.1.5`.

# Example yaml files and outputs

A simple ruby yaml file.

```yaml
language: ruby
```

Based on the rules above the following would be output as the toolchains portion of the script.

```bash
#env toolchain
#rvm toolchain
source "$HOME/.rvm/scripts/rvm"
if ! rvm list | grep -q "1.9.3";then
  rvm install "1.9.3"
  rvm "1.9.3" do rvm gem install bundler
fi
rvm use 1.9.3
ruby --version
#jdk toolchain
export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64/"
export PATH="${JAVA_HOME}/bin:${PATH}"
java -version
```

Let's look at a slightly more complicated yaml file for Groovy based on Jervis.

```yaml
language: groovy
env:
  - GROOVY_VERSION="2.2.2"
jdk:
  - oraclejdk8
```

Based on the rules the following would be output as the toolchains portion of the script.

```bash
#env toolchain
export GROOVY_VERSION="2.2.2"
#jdk toolchain
export JAVA_HOME="/opt/java-8-oraclejdk-amd64/"
export PATH="${JAVA_HOME}/bin:${PATH}"
java -version
```

A more complicated matrix building yaml file based on [issue #7](https://github.com/samrocketman/jervis/issues/7).

```yaml
language: groovy
env:
  - GROOVY_VERSION="1.8.9"
  - GROOVY_VERSION="2.2.2"
  - GROOVY_VERSION="2.3.0"
jdk:
  - openjdk7
  - oraclejdk7
  - oraclejdk8
```

Here's the build matrix based on the rules.

```bash
#env toolchain
case ${env}
  0)
export GROOVY_VERSION="1.8.9"
    ;;
  1)
export GROOVY_VERSION="2.2.2"
    ;;
  2)
export GROOVY_VERSION="2.3.0"
    ;;
esac
#jdk toolchain
case ${jdk}
  0)
export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64/"
export PATH="${JAVA_HOME}/bin:${PATH}"
java -version
    ;;
  1)
export JAVA_HOME="/opt/java-7-oraclejdk-amd64/"
export PATH="${JAVA_HOME}/bin:${PATH}"
java -version
    ;;
  2)
export JAVA_HOME="/opt/java-8-oraclejdk-amd64/"
export PATH="${JAVA_HOME}/bin:${PATH}"
java -version
    ;;
esac
```