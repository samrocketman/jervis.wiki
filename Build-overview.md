This document is a brief outline of the build overview.

*Note: encrypted secrets were decrypted when the job was generated.*

1. Clone the repository and `cd` to it.
1. Decrypt encrypted files.
1. Clean up any private keys used for decryption (i.e. removing gpg private keys from the build agent, etc.).
1. Matrix building toolchains (i.e. set up the environment for the build like what version of python or ruby, etc).  This is the first time user configured code is executed from the `.jervis.yml`.  Setting up the matrix exclusions happen here as well.
1. Perform the build lifecycles in the following order.  Any one of the following steps can be overridden by the `.jervis.yml`.
  1. `before_install` - commands that run before the `install` step.  e.g. point rubygems at an internal gem caching proxy such as geminabox or Nexus.
  1. `install` - commands that run to assemble dependencies.
  1. `before_script` - commands that prepare your system for testing.  e.g. populate a database.
  1. `script` - run unit tests.
