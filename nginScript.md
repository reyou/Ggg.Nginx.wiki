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
