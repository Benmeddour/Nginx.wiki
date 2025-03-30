# What Is NGINX?
**NGINX** is open-source software designed to handle thousands of concurrent connections with minimal resource usage. It’s not just a web server—it’s a **multi-tool** for modern web infrastructure, capable of:
* Serving static content
* Proxying requests to backend servers
* Balancing traffic across multiple nodes
* Caching content for faster delivery
## Nginx as Web Server?
![webserver](https://github.com/Benmeddour/Nginx/blob/master/images/nginx_webserver.png)  
**NGINX** is a lightning-fast web server that delivers content when you visit websites. Here's how it works in 3 simple steps:

1. **You Request** - Type a URL in your browser
2. **NGINX Responds** - Instantly locates and sends the files (HTML, images, etc.)
3. **Page Loads** - Content appears in your browser

## Nginx as reverse proxy
![nginx_reverse_proxy](https://github.com/Benmeddour/Nginx/blob/master/images/nginx_proxy.png)  
**NGINX** acts as an **intermediary** between clients and backend servers, optimizing performance, security, and flexibility.
### How It Works:
1. **Client** → Sends a request to NGINX.
2. **NGINX** → Forwards the request to the appropriate backend server (e.g., Node.js, Python, Java).
3. **Backend** → Processes the request and sends back a response.
4. **NGINX** → Delivers the response to the client.

### Key Benefits  

✅ **Security**
* Hides backend server IP addresses (protects against direct attacks).
* Terminates SSL/TLS connections, offloading encryption from backend servers.

✅ **Performance**
* Caches frequently accessed content for faster delivery.
* Compresses responses (Gzip/Brotli) to reduce bandwidth usage.

✅ **Flexibility**
* Routes requests to different services (APIs, microservices, static files).
* Enables A/B testing, blue-green deployments, and canary releases.
### Advanced Features
* **Request/Response Modification** – Rewrite headers, URLs, or payloads.
* **Web Application Firewall (WAF)** – Filters malicious traffic.
* **Protocol Conversion** – HTTP ↔ WebSocket, HTTP/2 ↔ HTTP/1.1.
* **Microservices Routing** – Directs traffic based on paths (e.g., /api/ → API server).
## Nginx as load balancer
![nginx_loadBalancer](https://github.com/Benmeddour/Nginx/blob/master/images/nginx_loadBalancer.png)  
**NGINX** efficiently distributes incoming web traffic across multiple servers to:

* Prevent overload on any single server
* Maximize speed and capacity utilization
* Ensure high availability and reliability

**How It Works:**
1. **Client Request** → Hits the NGINX load balancer

2. **Traffic Distribution** → NGINX routes requests to backend servers using:  

   * Round Robin (default)
   * Least Connections
   * IP Hash
   * Weighted Distribution

3. **Server Response** → Returns content through NGINX to user

## NGINX as Other Features
* **HTTP Caching**: Stores frequently accessed content
* **TCP/UDP Proxy**: Handles non-HTTP traffic (e.g., databases)
* **API Gateway**: Manages microservices communication
* **Mail Proxy**: Routes email traffic (SMTP, IMAP)

# NGINX Architecture: How It Handles Requests at Scale
![nginx_architecture](https://media.geeksforgeeks.org/wp-content/uploads/20210708084058/outputonlinepngtools.png)  
NGINX uses a **master-worker** process model with an e**vent-driven**, **non-blocking** architecture to handle thousands of connections efficiently.
## Core Components
1. **Master Process ** 
  * _Controls_ worker processes (starts/stops/reloads).
  * _Reads_ configuration files (`nginx.conf`).
  * _Does NOT_ handle client requests directly.

2. **Worker Processes**  
   * _Handle all client requests_ (HTTP, TCP, etc.).
   * _Single-threaded but non-blocking_ (1 worker = 1 CPU core).
   * _Event-driven_: Uses epoll (Linux) or kqueue (BSD) to manage connections.

3. **Shared Memory**
   * Workers _share cache_ (SSL sessions, rate-limiting counters).
   * Reduces memory usage for high concurrency.

### How It Works (Step-by-Step)
1. **Client Connects** → Request reaches NGINX.
2. **Master Process** → Spawns worker(s) if needed.
3. **Worker Process** → Accepts the connection via event loop.
4. **Processing** → Reads request, serves static files or proxies to backend.
5. **Response** → Sends data back to the client.

# To Summarize
**NGINX** is a powerful and efficient web server that also functions as a reverse proxy, load balancer, and caching solution. It enhances performance, security, and scalability by efficiently handling thousands of connections using an event-driven, non-blocking architecture. Whether serving static content, managing traffic distribution, or securing web applications, NGINX is a versatile tool that optimizes modern web infrastructure. 🚀

# References

**Documentation**:

* [Official NGINX Website](https://nginx.org/en/)
* [NGINX Documentation](https://nginx.org/en/docs/)
* [NGINX Configuration Guide](https://www.nginx.com/resources/wiki/start/)

**Videos**:

* [NGINX Explained in 100 Seconds](https://youtu.be/JKxlsvZXG7c) - Quick overview
* [Full NGINX Tutorial with Node.js & Docker](https://youtu.be/q8OleYuqntY) - Hands-on project

**Articles**:

* [NGINX Configuration Beginner’s Guide](https://contabo.com/blog/nginx-configuration-beginners-guide/)
* [Installing NGINX on Linux](https://www.geeksforgeeks.org/what-is-nginx-web-server-and-how-to-install-it/)
* [Load Balancing Strategies](https://www.nginx.com/resources/glossary/load-balancing/)