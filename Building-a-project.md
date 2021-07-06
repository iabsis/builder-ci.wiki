# Notify your builder-ci to build a project

Building any project requires either a Git Hook or that a REST POST message is sent to the build server with information about the build to execute. There are several methods to trigger a build:

* Use git hooks (preferred)
* Use curl
* Use postman or similar

## Using git hooks

Git hooks are the best way to notify your builder that a new change in your source code is required to be built. Two examples are provided with the `/usr/share/doc/builder-ci/helpers/` folder.

* git-core.py : this is an example when used with a git bare folder. It fits perfectly when you use Redmine with Git. Copy the file into <git bare>/.git/hooks/post-receive and adapt it for your project (don't forget to make the file executable with `chmod +x <git bare>/.git/hooks/post-receive`).
* gitolite_hooks.py : use this file if you use gitolite. Copy the file to /<gitolite-path>/local/hooks/common/post-receive.d and adapt it for your project.

In all cases, you will have to edit the file to configure `builder_url` and `git_url` which is the base git URL of the project.

## Using curl

You can use curl with the similar format

~~~ bash
json='{
  "project": "builder-ci",
  "sources": {
    "method": "git",
    "options": {
      "url": "https://github.com/iabsis/builder-ci",
      "branch": "master"
    }
  },
  "builder": {
    "method": "docker",
    "options": {
      "image": "builder-bullseye"
    }
  },
  "notify": {
    "method": "redmine"
  }
}'
~~~

And trigger your build with 

~~~ bash
curl -X 'POST' \
  'http://localhost:5000/build' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d ${json}
~~~

Change 'localhost' if you run the command remotely.

## Using postman

Simply send a POST of the following json to `http://<ip of your server>:5000/build`. Remember to modify the json for your project.

~~~ json
{
  "project": "builder-ci",
  "sources": {
    "method": "git",
    "options": {
      "url": "https://github.com/iabsis/builder-ci",
      "branch": "master"
    }
  },
  "builder": {
    "method": "docker",
    "options": {
      "image": "builder-bullseye"
    }
  },
  "notify": {
    "method": "redmine"
  }
}
~~~

# Steps and Methods
Builder-CI executes several steps during the build process which are all defined within the json message.
Builder-CI will run steps in the following order:

1. **sources (mandatory)**: provides methods to fetch source code. The supported method is only git for now, but will be extended in the future.
1. **patcher (optional)**:  provides methods to alter the source code. There is no supported option for now, but patching will be extended in the future.
1. **builder (mandatory)**: provides methods to build the source code. Methods available are docker, pbuilder and rpmbuild.
1. **publish (mandatory)**: provides methods to publish the artifacts resulting from your build. Methods available are createrepo, local-folder, redmine and apt-ftparchive.

At each step, the following additional step is executed:

1. **notify (optional)**: provide methods to update the build status. Current only Redmine is supported, you can omit the step from the json if not using Redmin, more options will be available in the future.

# json format

The json format to be sent is the following:

~~~ json
{
  "project": "<project name>",
  "<step>": {
    "method": "<method>",
    "options": {
      "<option 1>": "<value 1>",
      "<option 2>": "<value 2>"
    }
  },
  "<step>": {
    "method": "<method>",
    "options": {
      "<option 1>": "<value 1>"
    }
  },
  ...
}
~~~

example:

~~~ json
{
  "project": "builder-ci",
  "sources": {
    "method": "git",
    "options": {
      "url": "https://projects.iabsis.com/git/builder-ci",
      "branch": "master"
    }
  },
  "builder": {
    "method": "docker",
    "options": {
      "image": "builder-bullseye"
    }
  }
}
~~~

Breakdown of the above:

1. Sources: the git method is called which pulls the source code from the Master branch of the https://projects.iabsis.com/git/builder-ci project.
2. Patcher: no actions defined.
3. Builder: Docker is used with the Bullseye image to perform the build.
4. Publisher: no action defined, auto method will be defined instead.
5. Notify: no action defined, no notifications will be sent.

A complete example json file with all methods and options is available at https://projects.iabsis.com/projects/builder-ci/files

# Yaml format
Build-ci also supports the yaml format when placing the configuration within the source code project (not via curl or postman).
Add a file called `builder.yml` at the root of your source code project. This file is similar to the json file however you do not need to specify the "sources" step or define "project" attribute.

example

~~~
builder:
- method: docker
  options:
    image: builder-centos8
    env:
      SPEC_PATH: redhat/builder.spec
publish:
- method: redmine
  options:
    file: builder.rpm
~~~

## Configuring default Build-CI options using builder.conf

If you don't want to expose sensitive data that is used by all projects, you can configure default options within the file `/etc/builder-ci/builder-ci.conf`. If an option is required by a method (e.g. api key for Redmine publish method), these options can be taken from the configuration file.

~~~ conf
[redmine]

url = http://<redmine url>/
key = abcd1234efgh
~~~

## Methods and Options override order

If an option is defined in both the builder.yml + json POST + builder.conf, the options will be used in this order:

1. Attempt to get methods and options from builder.yml
2. If no methods in builder.yml, attempt to get methods and options from json POST
3. If no methods defined in both builder.yml and json POST, try to guess automatically the values
4. If the option requested by the method is missing from both builder.yml and the json POST, try to get value into the builder.conf file.

## About meta

Meta data is stored in key/value pairs and is used by various methods during the build. For example, the git method will return commit_id which will be then used by the Redmine notify method. The main difference between options and meta is that meta is available globally while options are specific for the method currently ran.