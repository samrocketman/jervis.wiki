# Why readFile strings?

`readFile()` strings are a way to store the contents of a script in your repository and have it included in the yaml file as if you wrote it directly.  This is also useful for using in a [`toolchains.json` file](Specification-for-toolchains-file) because the `${jervis_toolchain_ivalue}` will be interpolated in this script.

If `readFile(/path/file.sh)` is used where supported then it will read the file off of the filesystem.  It will read the file from the filesystem relative to the root of the git repository.  The file path inside of `readFile()` MUST start with a `/` (e.g. `/path/file.sh`).  That means the following is an invalid `readFile()` string: `readFile(path/file.sh)`.

# readFile in the yaml

```yaml
language: java
before_script: readFile(/path/to/file.sh)
```

# readFile under the hood

The `readFile()` string uses logic from the `fileIO` class.  An example straight from the [Jervis groovydoc][groovydoc]...

```groovy
import jervis.tools.fileIO
//mystring path is relative to the root of the git repository
def mystring = "readFile(/src/testResources/sample_script.sh)"
def x = new fileIO()
print "Is readFile? " + x.isReadFile(mystring) + "\n"
print "Does the file exist?" + x.fileExists(mystring) + "\n"
println "What are the contents of the file?"
println x.readFile(mystring)
```

In this case, the file [`<git repository root>/src/testResources/sample_script.sh`][sample_script] will be read.



[groovydoc]: https://samrocketman.github.io/jervis/index.html?jervis/tools/fileIO.html
[sample_script]: https://github.com/samrocketman/jervis/blob/master/src/testResources/sample_script.sh