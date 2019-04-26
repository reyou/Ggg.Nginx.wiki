### strace
* https://explainshell.com/explain/1/strace

```
$ strace - trace system calls and signals
```

![](https://i.imgur.com/mEPfxat.png)

### HttpRequest Processing

![](https://i.imgur.com/4LHRlJh.png)

***
### Rewriting HTTP Responses
* https://docs.nginx.com/nginx/admin-guide/web-server/web-server/#rewriting-http-responses
* http://nginx.org/en/docs/http/ngx_http_rewrite_module.html?&_ga=2.169578793.967948214.1545061304-906192513.1544827660#rewrite
```
rewrite regex replacement [flag];
```
If a replacement string starts with “http://”, “https://”, or “$scheme”, the processing stops and the redirect is returned to a client.

An optional flag parameter can be one of:

#### last
stops processing the current set of **ngx_http_rewrite_module** directives and **starts a search for a new location** matching the changed URI;
#### break
stops processing the current set of ngx_http_rewrite_module directives as with the break directive;
#### redirect
returns a temporary redirect with the **302 code**; used if a replacement string does not start with “http://”, “https://”, or “$scheme”;
#### permanent
returns a **permanent redirect** with the 301 code.

#### Example:

Example:
```
server {
    ...
    rewrite ^(/download/.*)/media/(.*)\..*$ $1/mp3/$2.mp3 last;
    rewrite ^(/download/.*)/audio/(.*)\..*$ $1/mp3/$2.ra  last;
    return  403;
    ...
}
```
But if these directives are put inside the “/download/” location, the last flag **should be replaced by break**, or **otherwise nginx will make 10 cycles and return the 500 error**:

```
location /download/ {
    rewrite ^(/download/.*)/media/(.*)\..*$ $1/mp3/$2.mp3 break;
    rewrite ^(/download/.*)/audio/(.*)\..*$ $1/mp3/$2.ra  break;
    return  403;
}
```

![](https://i.imgur.com/13dSNWR.png)

### Location Modifiers

![](https://i.imgur.com/3sxXSpe.png)

### Request Flow

![](https://i.imgur.com/w2uuWr4.png)

### Web Server
* Title:	NGINX Docs | Configuring NGINX Plus as a Web Server
  * Url:	https://docs.nginx.com/nginx/admin-guide/web-server/web-server/

If there are several servers that match the IP address and port of the request, NGINX Plus tests the request’s **Host header field** against the server_name directives in the server blocks. The parameter to **server_name** can be a **full (exact) name, a wildcard, or a regular expression**. A wildcard is a character string that includes the asterisk (*) at its beginning, end, or both; the asterisk matches any sequence of characters. NGINX Plus uses the **Perl syntax for regular expressions; precede them with the tilde (~)**. This example illustrates an exact name.

```
server {
    listen      80;
    server_name example.org www.example.org;
    ...
}
```

Examples: `*.example.org, mail.*`

### Title: error_log
* Url:	http://nginx.org/en/docs/ngx_core_module.html#error_log

The second parameter determines the level of logging, and can be one of the following: `debug, info, notice, warn, error, crit, alert, or emerg`. Log levels above are listed in the order of **increasing severity**. Setting a certain log level will cause all messages of the specified and more severe log levels to be logged. For example, the default level error will cause error, crit, alert, and emerg messages to be logged. If this parameter is omitted then error is used.

```
error_log  /home/temp/logs.log info;
```

### Title:	apt - Cannot remove NGINX - Ask Ubuntu
* Url:	https://askubuntu.com/questions/457040/cannot-remove-nginx

* Title:	debian - Can't uninstall or disable nginx - Unix & Linux Stack Exchange
   * Url:	https://unix.stackexchange.com/questions/360115/cant-uninstall-or-disable-nginx

```
$ apt-cache search nginx | grep ^nginx | awk ' { print $1 } '
$ dpkg -l  | awk ' { print $2 } '  | grep ^nginx
```
```
$ sudo apt-get --purge autoremove nginx*
$ sudo dpkg --purge nginx-common nginx-full
```

### Logging Settings
```
access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log;
```
### How to serve images with nginx

![](https://i.imgur.com/OarU1G4.png)
```
/etc/nginx/sites-enabled/default
```
![](https://i.imgur.com/GJEa3rr.png)

***
A signal may also be sent to nginx processes with the help of Unix tools such as the **kill utility**. In this case a signal is sent directly to a process with a given process ID. The process ID of the nginx master process is written, by default, to the nginx.pid in the directory 
* /usr/local/nginx/logs or 
* /var/run. 

For example, if the master process ID is 1628, to send the QUIT signal resulting in nginx’s graceful shutdown, execute:
```
$ netstat -lnp | grep 1025
$ kill -s QUIT 1628
```
For getting the list of all running nginx processes, the ps utility may be used, for example, in the following way:

```
$ sudo ps -ax | grep nginx

12009 ?        Ss     0:00 nginx: master process nginx
12010 ?        S      0:00 nginx: worker process
12011 ?        S      0:00 nginx: worker process
12012 ?        S      0:00 nginx: worker process
12013 ?        S      0:00 nginx: worker process
12107 pts/0    R+     0:00 grep --color=auto nginx
```
```
$ netstat --tcp --listen --numeric-ports -p

Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.1:2380          0.0.0.0:*               LISTEN      1024/etcd       
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      13861/nginx: worker
tcp        0      0 0.0.0.0:8082            0.0.0.0:*               LISTEN      13262/nginx.conf
tcp        0      0 0.0.0.0:8083            0.0.0.0:*               LISTEN      21891/test.conf 
tcp        0      0 0.0.0.0:8084            0.0.0.0:*               LISTEN      21684/nginx.conf
tcp        0      0 127.0.1.1:53            0.0.0.0:*               LISTEN      1260/dnsmasq    
tcp        0      0 127.0.0.1:631           0.0.0.0:*               LISTEN      10832/cupsd     
tcp        0      0 127.0.0.1:60922         0.0.0.0:*               LISTEN      5370/code       
tcp        0      0 127.0.0.1:40829         0.0.0.0:*               LISTEN      2563/kubelet    
tcp        0      0 127.0.0.1:10248         0.0.0.0:*               LISTEN      2563/kubelet    
tcp        0      0 127.0.0.1:10249         0.0.0.0:*               LISTEN      1017/kube-proxy 
tcp        0      0 127.0.0.1:6379          0.0.0.0:*               LISTEN      7746/redis-server 1
```
```
$ ps -Flww -p THE_PID

F S UID        PID  PPID  C PRI  NI ADDR SZ WCHAN    RSS PSR STIME TTY          TIME CMD
1 S root     13262  1973  0  80   0 - 10304 sigsus   924   1 10:49 ?        00:00:00 nginx: master process nginx -p /home/tshipahi/getting-started/intro/ -c conf/nginx.conf
```
***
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
