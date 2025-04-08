## Introduction 
Choosing the right web server is a crucial step when setting up a website or a server. Two of the most popular choices are **Apache HTTP Server** and **NGINX**. Both are open-source and power a significant portion of the internet. While they serve similar functions, they have fundamental differences in their design and how they handle web traffic. Let's delve into some of these key distinctions.
## Basic Architecture: How They Handle Connections

The core difference between Apache and NGINX lies in their **architectural design**. This affects how they manage connections and respond under varying traffic conditions.  
* **Apache** employs a **process-driven approach**. By default, it creates a _new thread or process for each incoming request_. Apache offers **Multi-Processing Modules (MPMs)**, allowing administrators to choose different connection handling algorithms. The main MPMs include Prefork (process-based, one thread per process), Worker (multi-threaded, multiple threads per process), and Event (event-driven within threads). Older Apache versions often used `mpm_worker` and `mpm_prefork`, while newer versions can use `mpm_event`. However, Apache's basic architecture can lead to **heavy resource consumption**, especially under high load.
   ![apache request handling](https://serverguy.com/wp-content/uploads/2019/01/apache-request-handling.png)  
  **Figure 1: Apache HTTP Server Request Handling Workflow**  
    
* **NGINX**, on the other hand, utilizes an **event-driven architecture**. It is designed to **handle multiple requests within a single thread** in a non-blocking, asynchronous manner. NGINX has a **master process** and **multiple worker** processes that efficiently manage connections. This architecture allows NGINX to be **lightweight and faster**, capable of handling thousands of concurrent connections with limited resources. NGINX was initially created to address the "C10K problem" - handling ten thousand concurrent connections.   
![nginx event driven](https://serverguy.com/wp-content/uploads/2019/01/nginx-event-driven.png)  
   **Figure 2: How Nginx Handles Requests Using Event-Driven Architecture**

## Performance: Static vs Dynamic Content
Apache and NGINX process static and dynamic content differently, impacting their performance in various scenarios.
* **Static Content: NGINX generally outperforms Apache in serving static content**. NGINX's architecture is better equipped to handle the load of serving static files like CSS, JavaScript, and images. Benchmarks suggest NGINX can be significantly faster than Apache when serving static content under simultaneous connections. NGINX can serve static resources directly without involving PHP or other processors, reducing overhead. Figure: Source mentions an image showing the number of static content requests processed per second, clearly favoring NGINX. Including such a graph would be beneficial. _This small image shows the no. of static content requests processed per second. Nginx clearly surpasses Apache here!_  
![Static content comparison](https://serverguy.com/wp-content/uploads/2019/01/Static-content-comparison.png) 

* **Dynamic Content: Apache can process dynamic content directly within the server** by using modules to embed language processors like PHP (`mod_php`) into its worker processes. This allows it to execute dynamic content requests internally. **NGINX, however, does not have native capabilities to process dynamic content**. Instead, it **passes requests for dynamic content to external processors** like PHP-FPM (FastCGI Process Manager). NGINX then waits for the processed content and delivers it to the client. While this sounds more complex, it can contribute to NGINX's speed by keeping the core server lightweight. In terms of performance for dynamic content, both servers can perform well, and the difference might be less pronounced than with static content. _Here’s the comparison of the dynamic content request numbers per second. Looks like there is little difference._
![Dynamic content comparison](https://serverguy.com/wp-content/uploads/2019/01/Dynamic-content-comparison.png)

## Configuration: Centralized vs Distributed
The way Apache and NGINX handle configuration also differs significantly.

* **Apache allows for distributed configuration through `.htaccess` files**. These files, placed in content directories, allow non-privileged users to control certain aspects of their website's behavior without direct access to the main server configuration. `.htaccess` files are read and interpreted with each request. This feature is particularly useful in shared hosting environments

* **NGINX does not support `.htaccess` files or any mechanism for distributed configuration outside the main configuration file(s)**. All configuration is typically done in the central NGINX configuration files. While this limits flexibility, it can **improve performance** because NGINX doesn't need to search for and interpret `.htaccess` files on every request.

## Modules: Flexibility and Extensibility
Both Apache and NGINX are extensible through modules, but they differ in how these are handled.  

* **Apache boasts a large number of dynamically loadable modules**. Apache has around 60 official modules, and many unofficial ones are also available. **Dynamic loading** allows modules to be enabled or disabled as needed without recompiling the server. This provides **high flexibility** in customizing the web server's functionality. Examples of Apache modules include `mod_proxy`, `mod_http`, `mod_php`, `mod_evasive`, `mod_headers`, `mod_expires`, `mod_authz_host`, `mod_mime`, and `mod_alias`.

* **NGINX's core modules are generally compiled directly into the server binary** and are **not dynamically loadable** in the open-source version. While NGINX has a selection of official and third-party modules, adding or removing them usually requires recompiling NGINX. NGINX Plus, the commercial version, offers dynamic module loading. This approach can be seen as more secure as arbitrary components cannot be easily hooked into the server. NGINX's module system focuses on including only the functionality intended for use, contributing to its lightweight nature.

## Request Interpretation: Filesystem vs URI
The way Apache and NGINX interpret client requests and map them to resources also differs.  
* **Apache tends to interpret requests as file system locations** by default. It maps the requested URI to a physical path on the server's file system. While Apache can work with URI locations for more abstract resources using `<Location>` blocks, its primary approach leans towards the file system. This is also reflected in its use of `.htaccess` files for directory-specific configurations.  

* **NGINX primarily interprets requests as URIs**. Designed also as a reverse proxy and load balancer, it focuses on understanding and processing URI patterns. NGINX configuration involves defining how to respond to different URI request patterns using `server` and `location` blocks. It checks the file system only when it's ready to serve the request. This URI-based interpretation allows NGINX to function effectively not just as a web server but also as a proxy server, load balancer, and HTTP cache. Source suggests NGINX often wins in transfer rate due to its quicker interpretation.

![transfer rate apache vs nginx](https://serverguy.com/wp-content/uploads/2019/01/transferrateapach3evsnginx.png)  
 **Figure 3: Which is Faster? Apache vs Nginx Transfer Speed**

> ### Winner:  
>  Seems like Nginx has won because of its quicker interpretation and response.

## OS Support
Both Apache and NGINX have broad operating system support.
* **Apache supports all Unix-like systems, including Linux and BSD, and has full support for Microsoft Windows**.

* **NGINX also supports almost all Unix-like operating systems and has some support for Windows**, although its Windows performance is generally considered not as strong as on other platforms.
## Summary
![Apache Vs NGINX](https://serverguy.com/wp-content/uploads/2020/10/Apache-Vs-NGINX-Infographic_Edit-2_New-SG-Logo.png)  
**Figure : Apache vs NGINX – A Summary of Key Differences and Performance**

## Working with Both Apache and NGINX
While each server has its strengths, many users combine _NGINX_ and _Apache_ to get the best of both worlds. The common approach is to place **NGINX in front as a reverse proxy**, handling incoming client requests. 

![Apache and NGINX](https://www.atatus.com/blog/content/images/size/w1000/2021/11/Apache-and-NGINX.png)

### Why this setup works:
* _NGINX_ handles static content quickly and efficiently, managing large numbers of connections.

* _Dynamic content_ is forwarded to _Apache_, which processes it and sends the results back through NGINX to the client.

* This reduces Apache’s load and improves overall performance.

* It also supports easy scaling by adding more backend servers behind NGINX.

This hybrid model is often seen as the ideal architecture—leveraging NGINX’s speed and connection handling with Apache’s power for dynamic content.

# references
### videos: 
* [Apache VS Nginx](https://youtu.be/9nyiY-psbMs?list=TLGGZINrMY8fhRwwODA0MjAyNQ)
* [Best Web Server? Apache vs Nginx vs OpenLiteSpeed (static content speed test)](https://youtu.be/BAMkvEvpol0)

### Articles:
* [Apache Vs NGINX – Which Is The Best Web Server for You?](https://serverguy.com/apache-vs-nginx/)
* [Nginx vs Apache: Web Server Showdown](https://kinsta.com/blog/nginx-vs-apache/)
* [Apache vs NGINX: How to Choose The Right One?](https://www.atatus.com/blog/apache-vs-nginx-comparison/)
* [Apache vs Nginx: Practical Considerations](https://www.digitalocean.com/community/tutorials/apache-vs-nginx-practical-considerations)
* [Difference between Apache and Nginx](https://www.geeksforgeeks.org/difference-between-apache-and-nginx/)
