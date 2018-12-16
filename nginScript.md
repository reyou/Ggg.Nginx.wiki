### The NGINX JavaScript Module Is Not Node.js
nginScript **does not aim to turn** NGINX or NGINX Plus into an **application server**. In simple terms, the use cases for nginScript are **akin to middleware**, as the **code execution happens between the client and the content**. 
Technically speaking, while Node.js shares two things with the combination of nginScript and NGINX or NGINX Plus – an event‑driven architecture and the JavaScript programming language – the **similarities end there**.

Node.js uses the Google V8 JavaScript engine, whereas nginScript is a bespoke implementation of the ECMAScript standards, designed specifically for NGINX and NGINX Plus. Node.js has a persistent JavaScript virtual machine in memory and performs routine garbage collection for memory management, whereas nginScript initializes a new JavaScript virtual machine and the necessary memory for each request and frees the memory when the request is completed.

***

* Title:	Introduction to the NGINX JavaScript Module | NGINX
  * Url:	https://www.nginx.com/blog/introduction-nginscript/
