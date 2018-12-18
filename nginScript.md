### Loading nginScript for Open Source NGINX
* Title:	Introduction to the NGINX JavaScript Module | NGINX
  * Url:	https://www.nginx.com/blog/introduction-nginscript/#nginscript-oss-load

* Install the prebuilt package.

http://nginx.org/en/linux_packages.html#mainline

For Ubuntu replace codename with Ubuntu distribution codename, and append the following to the end of the `/etc/apt/sources.list` file:
```
$ lsb_release -a

No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 18.04.1 LTS
Release:        18.04
Codename:       bionic

$ uname -a

Linux ggguser-VirtualBox 4.15.0-42-generic #45-Ubuntu SMP 
Thu Nov 15 19:32:57 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux
```
#### Template
```
deb http://nginx.org/packages/mainline/ubuntu/ codename nginx
deb-src http://nginx.org/packages/mainline/ubuntu/ codename nginx
```
#### Example
```
deb http://nginx.org/packages/mainline/ubuntu/ bionic nginx
deb-src http://nginx.org/packages/mainline/ubuntu/ bionic nginx
```

For Ubuntu and Debian systems:
```
$ sudo apt-get update
$ cd /home/ggguser/Downloads
$ sudo apt-key add nginx_signing.key
$ sudo apt-get install nginx-module-njs
$ sudo apt-get install nginx 
```
* Enable the module by including a load_module directive for it in the top‑level ("main") context of the nginx.conf configuration file (not in the http or stream context). This example loads the nginScript modules for both HTTP and TCP/UDP traffic.
```
load_module modules/ngx_http_js_module.so;
load_module modules/ngx_stream_js_module.so;
```


* Title:	njs scripting language
  * Url:	http://nginx.org/en/docs/njs/

### The NGINX JavaScript Module Is Not Node.js
nginScript **does not aim to turn** NGINX or NGINX Plus into an **application server**. In simple terms, the use cases for nginScript are **akin to middleware**, as the **code execution happens between the client and the content**. 
Technically speaking, while Node.js shares two things with the combination of nginScript and NGINX or NGINX Plus – an event‑driven architecture and the JavaScript programming language – the **similarities end there**.

Node.js uses the Google V8 JavaScript engine, whereas nginScript is a bespoke implementation of the ECMAScript standards, designed specifically for NGINX and NGINX Plus. Node.js has a persistent JavaScript virtual machine in memory and performs routine garbage collection for memory management, whereas nginScript initializes a new JavaScript virtual machine and the necessary memory for each request and frees the memory when the request is completed.

***

* Title:	Introduction to the NGINX JavaScript Module | NGINX
  * Url:	https://www.nginx.com/blog/introduction-nginscript/

### Install

The njs dynamic modules for nginx have been installed.
To enable these modules, add the following to `/etc/nginx/nginx.conf`
and reload nginx:
```
    load_module modules/ngx_http_js_module.so;
    load_module modules/ngx_stream_js_module.so;
```
Please refer to the modules documentation for further details:
* http://nginx.org/en/docs/njs/
* http://nginx.org/en/docs/http/ngx_http_js_module.html
* http://nginx.org/en/docs/stream/ngx_stream_js_module.html

```
root@shipahi-VirtualBox:/etc/nginx# sudo apt-get install nginx-module-njs
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
  nginx
The following NEW packages will be installed:
  nginx nginx-module-njs
0 upgraded, 2 newly installed, 0 to remove and 1 not upgraded.
Need to get 0 B/1,051 kB of archives.
After this operation, 4,820 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
sh: 0: getcwd() failed: No such file or directory
sh: 0: getcwd() failed: No such file or directory
sh: 0: getcwd() failed: No such file or directory
Selecting previously unselected package nginx.
(Reading database ... 163098 files and directories currently installed.)
Preparing to unpack .../nginx_1.15.7-1~bionic_amd64.deb ...
----------------------------------------------------------------------

Thanks for using nginx!

Please find the official documentation for nginx here:
* http://nginx.org/en/docs/

Please subscribe to nginx-announce mailing list to get
the most important news about nginx:
* http://nginx.org/en/support.html

Commercial subscriptions for nginx are available on:
* http://nginx.com/products/

----------------------------------------------------------------------
Unpacking nginx (1.15.7-1~bionic) ...
Selecting previously unselected package nginx-module-njs.
Preparing to unpack .../nginx-module-njs_1.15.7.0.2.6-1~bionic_amd64.deb ...
Unpacking nginx-module-njs (1.15.7.0.2.6-1~bionic) ...
Processing triggers for ureadahead (0.100.0-20) ...
Setting up nginx (1.15.7-1~bionic) ...
Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → /lib/systemd/system/nginx.service.
Processing triggers for systemd (237-3ubuntu10.9) ...
Processing triggers for man-db (2.8.3-2ubuntu0.1) ...
Setting up nginx-module-njs (1.15.7.0.2.6-1~bionic) ...
----------------------------------------------------------------------

The njs dynamic modules for nginx have been installed.
To enable these modules, add the following to /etc/nginx/nginx.conf
and reload nginx:

    load_module modules/ngx_http_js_module.so;
    load_module modules/ngx_stream_js_module.so;

Please refer to the modules documentation for further details:
http://nginx.org/en/docs/njs/
http://nginx.org/en/docs/http/ngx_http_js_module.html
http://nginx.org/en/docs/stream/ngx_stream_js_module.html

----------------------------------------------------------------------
Processing triggers for ureadahead (0.100.0-20) ...
```

## njs.dump()

For example you can return it as a body of the http reply:
```
r.error(njs.dump(r));
r.return(200, njs.dump(r));
```



* Title:	JSON.stringify doesn't work for external objects · Issue #69 · nginx/njs
  * Url:	https://github.com/nginx/njs/issues/69

### Request.json
```
{
    "variables": {
      "type": "object",
      "props": [
        "getter"
      ]
    },
    "subrequest": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "status": {
      "type": "property",
      "props": [
        "getter",
        "setter"
      ]
    },
    "log": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "args": {
      "type": "object",
      "props": [
        "getter",
        "foreach",
        "next"
      ]
    },
    "requestBody": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "body": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "responseBody": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "response": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "sendHeader": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "finish": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "httpVersion": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "remoteAddress": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "headersOut": {
      "type": "object",
      "props": [
        "getter",
        "setter",
        "foreach",
        "next"
      ]
    },
    "internalRedirect": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "parent": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "headers": {
      "type": "object",
      "props": [
        "getter",
        "foreach",
        "next"
      ]
    },
    "send": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "method": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "uri": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "error": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "headersIn": {
      "type": "object",
      "props": [
        "getter",
        "foreach",
        "next"
      ]
    },
    "warn": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "return": {
      "type": "method",
      "props": [
        "method"
      ]
    }
  }
```

### Reply.json
```
{
    "variables": {
      "type": "object",
      "props": [
        "getter"
      ]
    },
    "subrequest": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "status": {
      "type": "property",
      "props": [
        "getter",
        "setter"
      ]
    },
    "log": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "args": {
      "type": "object",
      "props": [
        "getter",
        "foreach",
        "next"
      ]
    },
    "requestBody": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "body": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "responseBody": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "response": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "sendHeader": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "finish": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "httpVersion": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "remoteAddress": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "headersOut": {
      "type": "object",
      "props": [
        "getter",
        "setter",
        "foreach",
        "next"
      ]
    },
    "internalRedirect": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "parent": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "headers": {
      "type": "object",
      "props": [
        "getter",
        "foreach",
        "next"
      ]
    },
    "send": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "method": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "uri": {
      "type": "property",
      "props": [
        "getter"
      ]
    },
    "error": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "headersIn": {
      "type": "object",
      "props": [
        "getter",
        "foreach",
        "next"
      ]
    },
    "warn": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "return": {
      "type": "method",
      "props": [
        "method"
      ]
    }
  }
```

### Response.json
```
{
    "headers": {
      "type": "object",
      "props": [
        "getter",
        "setter",
        "foreach",
        "next"
      ]
    },
    "status": {
      "type": "property",
      "props": [
        "getter",
        "setter"
      ]
    },
    "contentType": {
      "type": "property",
      "props": [
        "getter",
        "setter"
      ]
    },
    "contentLength": {
      "type": "property",
      "props": [
        "getter",
        "setter"
      ]
    },
    "sendHeader": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "send": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "finish": {
      "type": "method",
      "props": [
        "method"
      ]
    },
    "return": {
      "type": "method",
      "props": [
        "method"
      ]
    }
  }
```