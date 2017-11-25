**_Varnish_** is a powerful and flexible caching HTTP reverse proxy. It can be installed in front of any web server to cache it's content, which will improve speed and reduce server load. When client requests a webpage, Varnish first tries to send it from cache. If the page is not cached, Varnish forwards the request to the backend server, fetches the response, stores it in the cache, and delivers it to the client. 
![](https://github.com/kbab6aoo/HowToArticles/blob/myHowToArticles/images/VarnishDebian.png)
When cached resources is requested through Varnish, the request doesn't reach the web server or involve PHP or MySQL execution. Instead, Varnish reads it from memory, delivering the cached page in a matter of microseconds.

One Varnish drawback is that it doesn't support SSL-encrypted traffic. You can circumvent this issue by using **Nginx** for both SSL decryption and as a backend web server. Using Nginx for both tasks reduces the complexity of the setup, leading to fewer potential points of failure, lower resources consumption, and fewer components to maintain.

Both Varnish and Nginx are versatile tools with a variety of uses. This guide uses Varnish 4.0, which comes included in Debian 8 repositories, and presents a basic setup that you can refine to meet your specific needs.  

## **How Varnish and Nginx Work Together**  
In this guide, we will configure Nginx and Varnish for two WordPress sites:
- www.example-over-http.com will be an unencrypted, HTTP-only site.
- www.example-over-https.com will be a separate, HTTPS-encrypted site.  

For HTTP traffic, Varnish will listen on port `80`. If content is found in the cache, Varnish will serve it. If not, it will pass the request to Nginx on port `8080`. In the second case, Nginx will send the requested content back to Varnish on the same port, then Varnish will store the fetched content in the cache and deliver it to the client on port `80`.  

For HTTPS traffic, Nginx will listen on port `443` and send decrypted traffic to Varnish on port `80`. If content is found in the cache, Varnish will send the unencrypted content from the cache back to Nginx, which will encrypt it and send it to the client. If content is not found in the cache, Varnish will request it from Nginx on port `8080`, store it in the cache, and then send it unencrypted to frontend Nginx, which will encrypt it and send it to the client’s browser.  

Our setup is illustrated below. Please note that the frontend Nginx and the backend Nginx are one and are on the same server:

![Nginx Diagram..!](https://github.com/kbab6aoo/HowToArticles/blob/myHowToArticles/images/varnishNginxDiagram.png)
This tutorial assumes that you have SSH access to your server running Debian 8 (Jessie)

## Before You Begin - Checklist
1. Secure your server and create a standard user account
2. Create a LEMP Stack on Debian 8
3. Update your system
## Install and Configure Varnish
For all steps in this section, replace `203.0.113.100` with your servers' public IPv4 address, and `2001:DB8::1234` with it's IPv6 address.
1. Update your package repositories and install Varnish:
```
sudo apt-get update
sudo apt-get install varnish
```
2. Open `/etc/default/varnish` with sudo rights. To make sure Varnish starts at boot, under `Should we start varnishd at boot?` set the `START` to `yes`:
File excerpt: **/etc/default/varnish**
```
START=yes
```
3. In the `Alternative 2` section, make the following changes to `DAEMON_OPTS`:
File excerpt: **/etc/default/varnish**
```
DAEMON_OPTS="-a :80 \
            -T localhost:6082 \
            -f /etc/varnish/custom.vcl \
            -S /etc/varnish/secret \
            -s malloc,1G"
```
This will set Varnish to listen on port `80` and will instruct it to use the `custom.vcl` configuration file. The custom configuration file is used so that future updates to Varnish do not overwrite changes to `default.vcl`.  

The `-s malloc,1G` line sets the maximum amount of RAM that will be used by Varnish to store content. This value can be adjusted to suit your needs, taking into account the server’s total RAM along with the size and expected traffic of your website. For example, on a system with 4 GB of RAM, you can allocate 2 or 3 GB to Varnish.

When you’ve made these changes, save and exit the file.

## Create a Custom Varnish Configuration File

1. To start customizing your Varnish configuration, create a new file called custom.vcl:
```
sudo touch /etc/varnish/custom.vcl
```
2. Varnish configuration uses a domain-specific language called Varnish Configuration Language (VCL). First, specify the VCL version used:  

File excerpt: **/etc/varnish/custom.vcl**















