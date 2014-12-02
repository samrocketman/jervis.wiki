# Initially target single jobs

Read the YAML file.

1. Job generation has two parameters: `project`, `reference`.
  * If `reference` is not an empty string then Generate a job for that reference subject to the following conditions.  If a reference is not passed then use the default branch to generate all of the jobs subject to the following conditions.
    * If a [whitelist][specify_branches] is used then check to see if the reference is in the whitelist.  If it is then generate the job.  Otherwise, skip to the next step.
    * If a [blacklist][specify_branches] is used then check to see if the reference is in the blacklist.  If it is then skip to the next step.  Otherwise, generate the job.
    * If both a whitelist and a blacklist are used then the blacklist is ignored just like on Travis CI.
1. For the `reference` or for each branch of the project do the following.
  * If `.jervis.yml` exists then use that instead of `.travis.yml`.  Otherwise fallback to `.travis.yml`.


[specify_branches]: http://docs.travis-ci.com/user/build-configuration/#Specify-branches-to-build