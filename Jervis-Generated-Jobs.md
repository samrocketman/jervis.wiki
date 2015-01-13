# Setup generator job

The `Setup generator job` is the initial job that runs to generate the `_jervis_setup` and `_jervis_plugins` jobs to initially set up Jervis.  This job can be deleted after initial setup.

# _jervis_setup job

This job gets automatically generated initially.  This job can be deleted after initial setup.  This provides an initial setup page that will assist the user in a fresh instance of Jenkins and Jervis.

# _jervis_plugins job

This job gets automatically generated initially.  This job can be deleted after initial setup.  This provides a means to detect currently installed Jenkins plugins.  Jervis recognizes three categories of Jenkins plugins: Core, Recommended, Irrelevant.

* `Core` Jenkins plugins are required to be installed in order for Jervis job generation to operate correctly.  Things may break if any are missing.
* `Recommended` Jenkins plugins enhance the experience Jervis provides.  Nothing will break if these plugins are missing.  They can be added at any time and Jervis will detect they are available and start using them right away.
* `Irrelevant` Jenkins plugins are all other plugins and don't affect the operation at all.  This is the only time `Irrelevant` plugins are categorized or need mentioning.  Dependencies are also irrelevant because they're automatically installed.

### List of plugins

| Plugin  | Category |
| :------------ |:--:|
| cloudbees-folder | Core |
| github | Core |
| job-dsl | Core |
| view-job-filters | Core |
| postbuildscript | Core |
| clamav | Recommended |
| docker-plugin | Recommended |
| dropdown-viewstabbar-plugin | Recommended |
| embeddable-build-status | Recommended |

Required plugins:

* `Plugin:cloudbees-folder` - for organizing projects by GitHub organization/user.
* `Plugin:github` - to integrate with GitHub.  This plugin additionally installs `Plugin:git`, `Plugin:git-client`, and `Plugin:github-api`.
* `Plugin:job-dsl` - the DSL used to generate all of the jobs.
* `Plugin:postbuildscript` - provides support for `after_success`, `after_failure`, and `after_script` capabilities in the yaml file.
* `Plugin:view-job-filters` - for generating filtered views by project.

Recommended plugins:

* `Plugin:clamav` - scan artifacts for viruses using clam antivirus.
* `Plugin:docker-plugin` - Spin up build slaves for docker! This plugin additionally installs `Plugin:durable-task`.
* `Plugin:dropdown-viewstabbar-plugin` - when there's a large number of jobs then there will be a large number of views.  This plugin allows the views to be a dropdown list box instead of view tabs.  This allows for a more user friendly list for orgs with a large amount of projects.
* `Plugin:embeddable-build-status` - include a sweet build status in user documentation related to a project.

### Job parameters

None

### Job logic

It will fail if any `Core` plugins are missing.  It will still pass but alert a WARNING if any `Recommended` plugins are missing.

Core plugins

# Job to read YAML file

### Job parameters

* `project` - text box - the GitHub project.  e.g. `org/repository`
* `reference` - text box - A branch in the project.  e.g. `master`.
  * If `reference` is not an empty string then Generate a job for that reference.
  * If a reference is not passed then generate a job for each branch.
  * For each branch or `reference`, if `.jervis.yml` exists then use that instead of `.travis.yml`.  Otherwise fallback to `.travis.yml`.
  * If a [whitelist][specify_branches] is used in the `.travis.yml` then check to see if the reference is in the whitelist.  If it is then generate the job.  Otherwise, skip job generation.
  * If a [blacklist][specify_branches] is used in the `.travis.yml` then check to see if the reference is in the blacklist.  If it is then skip job generation.  Otherwise, generate the job.
    * If both a whitelist and a blacklist are used then the blacklist is ignored just like on Travis CI.

### Job logic

Read the YAML file.

1. Instantiate a `remote=GitHub` object to communicate with GH.
1. Set a `references` array.  If `reference != ""` then `def references=[reference]`.  Otherwise, `def references=remote.branches(project)`.
1. Loop over each element in the `references` array.

[specify_branches]: http://docs.travis-ci.com/user/build-configuration/#Specify-branches-to-build