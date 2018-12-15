To start nginx, run the executable file. Once nginx is started, it can be controlled by invoking the executable with the -s parameter. Use the following syntax:
```
$ sudo nginx 
# fast shutdown
$ sudo nginx -s stop 
# graceful shutdown 
$ sudo nginx -s quit 
# reloading the configuration file
$ sudo nginx -s reload 
# reopening the log files
$ sudo nginx -s reopen 
```
***

The way nginx and its modules work is **determined in the configuration file**. By default, the configuration file is named **nginx.conf** and placed in the directory 
* /usr/local/nginx/conf,  
* /etc/nginx,  
* or /usr/local/etc/nginx. 

nginx has **one master process and several worker processes**. The main purpose of the master process is to **read and evaluate configuration, and maintain worker processes**. **Worker processes do actual processing of requests**. nginx employs **event-based model** and OS-dependent mechanisms to efficiently distribute requests among worker processes. The number of worker processes is defined in the **configuration file** and may be fixed for a given configuration or automatically adjusted to the number of available CPU cores (see worker_processes).

***
### $ sudo nginx -h
```
nginx version: nginx/1.14.0 (Ubuntu)
Usage: nginx [-?hvVtTq] [-s signal] [-c filename] [-p prefix] [-g directives]

Options:
  -?,-h         : this help
  -v            : show version and exit
  -V            : show version and configure options then exit
  -t            : test configuration and exit
  -T            : test configuration, dump it and exit
  -q            : suppress non-error messages during configuration testing
  -s signal     : send signal to a master process: stop, quit, reopen, reload
  -p prefix     : set prefix path (default: /usr/share/nginx/)
  -c filename   : set configuration file (default: /etc/nginx/nginx.conf)
  -g directives : set global directives out of configuration file
```

***

* http://localhost/

```
Welcome to nginx!

If you see this page, the nginx web server is successfully installed and working. Further configuration is required.

For online documentation and support please refer to nginx.org.
Commercial support is available at nginx.com.

Thank you for using nginx.
```

### install on ubuntu
```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install nginx
```
