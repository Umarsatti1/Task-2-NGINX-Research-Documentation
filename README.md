# NGINX Research Documentation and Practical Implementation

------------------------------------------------------------------------

## **Project Overview**

This project provides a complete guide to setting up and configuring NGINX web server with advanced features including load balancing, SSL/TLS, caching, reverse proxy, and more. All tasks are performed on AWS EC2 instances running Ubuntu 24.04 LTS.

---

## Features

- Static content serving with root and index directives
- Reverse proxy with custom headers
- Load balancing (Round-robin, Least Connections, IP Hash, Weighted)
- SSL/TLS encryption with self-signed certificates
- Proxy caching with validation
- WebSocket support
- PHP-FPM integration
- URL rewriting and redirects
- Security headers and basic authentication
- Custom error pages
- Multi-site hosting with subdomains
- Rate limiting and connection management
- Custom logging and monitoring

### Install NGINX

``` bash
sudo apt update -y
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```