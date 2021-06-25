This step permits to check that your server is ready to receive builds.

## Check if Builder-CI services are up and running

As soon as Debian packages are installed, two services should be started automatically :

* builder-ci-api : Exposed web API used to trigger pipeline and builds.
* builder-ci-worker : Listens and run builds.

To check status of both server, just use the following command:

~~~ bash
systemctl status builder-ci-api builder-ci-worker
~~~

