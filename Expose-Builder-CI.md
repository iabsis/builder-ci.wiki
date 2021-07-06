Builder-CI API is currently not safe to be directly exposed on Internet. This guide will give you some example to expose the API over Internet thanks to Nginx Middle ware.

The first step is to install Nginx on the same server where you have Builder-CI API installed.

~~~
apt install nginx
~~~

Nginx can them be used to serve two part of the project :

- Expose API
- Serve built repositories (Redhat and Debian).

# Unsafe and quick example

The following Nginx will serve API under `/api` URL and packages under `/<project name>`.

~~~
server {
	listen 80 default_server;
	listen [::]:80 default_server;
       root /var/lib/repo/;
	index index.html index.htm;
	server_name _;
       rewrite ^/debian/([\w-]*)/(.*)$ /$1/debian/$2 last;
       autoindex on;

       location ^~ /api/ {
          proxy_set_header Host $host;
	   proxy_pass http://localhost:5000/;
       }
}
~~~