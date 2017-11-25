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
```
vcl 4.0;
```
3. Specify that the backend (Nginx) is listening on port `8080`, by adding the backend default directive:  

File excerpt: **/etc/varnish/custom.vcl**
```
backend default {
	.host = "localhost";
	.port = "8080";
}
```
4. Allow cache-purging requests only from localhost using the acl directive:  

File excerpt: **/etc/varnish/custom.vcl**  
```
acl purger {
	"localhost";
	"203.0.113.100";
	"2001:DB8::1234";
}
```
Remember to substitute your server's actual IP addresses for the example addresses.  

5. Create the `sub vcl_recv` routine, which is used when a request is sent by a HTTP client.  

File excerpt: **/etc/varnish/custom.vcl**  
```
sub vcl_recv {

}
```
The settings in the following steps should be placed inside the sub vcl_recv brackets:  

* Redirect HTTP requests to HTTPS for our SSL website:  

File excerpt: **/etc/varnish/custom.vcl**  
```
if (client.ip != "127.0.0.1" && req.http.host ~ "example-over-https.com") {
 set req.http.x-redir = "https://www.example-over-https.com" + req.url;
 return(synth(850, ""));
 }
```
Remember to replace the _**example domain**_ with your own.  

* Allow cache-purging requests only from the IP addresses in the above `acl purger` section (Step 4). If a purge request comes from a different IP address, an error message will be produced:  

File excerpt: /etc/varnish/custom.vcl

```
if (req.method == "PURGE") {
if (!client.ip ~ purger) {
return(synth(405, "This IP is not allowed to send PURGE requests."));
 	}
	return (purge);
}
```
* Change the X-Forwarded-For header:  

File excerpt: **/etc/varnish/custom.vcl**  

```
if (req.restarts == 0) {
if (req.http.X-Forwarded-For) {
set req.http.X-Forwarded-For = client.ip;
	}
}
```
* Exclude POST requests or those with basic authentication from caching:  

File excerpt: **/etc/varnish/custom.vcl**  

```
if (req.http.Authorization || req.method == "POST") {
return (pass);
}
```
* Exclude RSS feeds from caching:  

File excerpt: **/etc/varnish/custom.vcl**  

```
if (req.url ~ "/feed") {
return (pass);
}
```
* Tell Varnish not to cache the WordPress admin and login pages:  

File excerpt: **/etc/varnish/custom.vcl**  

```
if (req.url ~ "wp-admin|wp-login") {
return (pass);
}
```
* WordPress sets many cookies that are safe to ignore. To remove them, add the following lines:  

File excerpt: **/etc/varnish/custom.vcl**  
```
set req.http.cookie = regsuball(req.http.cookie, "wp-settings-\d+=[^;]+(; )?", "");
set req.http.cookie = regsuball(req.http.cookie, "wp-settings-time-\d+=[^;]+(; )?", "");
if (req.http.cookie == "") {
unset req.http.cookie;
	}
```
>### Note
>This is the final setting to be placed inside the sub `vcl_recv` routine. All directives in the following steps (from Step 6 onward) should be placed after the closing `}`.

6. Redirect HTTP to HTTPS using the sub `vcl_synth` directive with the following settings:  

File excerpt: **/etc/varnish/custom.vcl**  
```
sub vcl_synth {
 	if (resp.status == 850) {
    	set resp.http.Location = req.http.x-redir;
    	set resp.status = 302;
    	return (deliver);
 		}
}
```
7. Cache-purging for a particular page must occur each time we make edits to that page. To implement this, we use the sub vcl_purge directive:  

File excerpt: **/etc/varnish/custom.vcl**  
```
sub vcl_purge {
 	set req.method = "GET";
 	set req.http.X-Purger = "Purged";
 	return (restart);
	}
```
8. The sub `vcl_backend_response` directive is used to handle communication with the backend server, Nginx. We use it to set the amount of time the content remains in the cache. We can also set a grace period, which determines how Varnish will serve content from the cache even if the backend server is down. Time can be set in seconds (s), minutes (m), hours (h) or days (d). Here, we’ve set the caching time to 24 hours, and the grace period to 1 hour, but you can adjust these settings based on your needs:  

File excerpt: **/etc/varnish/custom.vcl**  
```
sub vcl_backend_response {
 	set beresp.ttl = 24h;
 	set beresp.grace = 1h;
```
9. Before closing the `vcl_backend_response` block with a bracket, allow cookies to be set only if you are on admin pages or WooCommerce-specific pages:  

File excerpt: **/etc/varnish/custom.vcl**  
```
 	if (bereq.url !~ "wp-admin|wp-login|product|cart|checkout|my-account|/?remove_item=") {
 	unset beresp.http.set-cookie;
 	}
}
```
Remember to include in the above series any page that requires cookies to work, for example `phpmyadmin|webmail|postfixadmin`, etc. If you change the WordPress login page from wp-login.php to something else, also add that new name to this series.  

>### Note
>The “WooCommerce Recently Viewed” widget, which displays a group of recently viewed products, uses a cookie to store recent user-specific actions and this cookie prevents Varnish from caching product pages when they are browsed by visitors. If you want to cache product pages when they are only browsed, before products are added to the cart, you must disable this widget. 
> 
>Special attention is required when enabling widgets that use cookies to store recent user-specific activities, if you want Varnish to cache as many pages as possible.






























