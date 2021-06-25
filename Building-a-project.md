Building any project requires to send a POST with more or less information about the project you wish to build. There are several method to trigger a build:

* Use git hooks (preferred)
* Use curl
* Use postman or similar

## Using git hooks

Git hooks is the best way to notify your builder that a new change in your source code is required to be build. Two examples are provided into `/usr/share/doc/builder-ci/helpers/` folders.

* git-core.py : this is an example when using with a git bare folder. It fits perfectly when you use Redmine with Git. Copy and adapt this file into <git bare>/.git/hooks/post-receive (don't forget to add execution bit with `chmod +x <git bare>/.git/hooks/post-receive`).
* gitolite_hooks.py : use this file if you use gitolite. Copy and adapt this file into /<gitolite-path>/local/hooks/common/post-receive.d

In all case, you will have to adapt in order to configure `builder_url` and `git_url` which is base git url.

