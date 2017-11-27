![Ubuntu Image Missing..!](https://github.com/kbab6aoo/HowToArticles/blob/master/images/bind9forUbuntu16_04.png)
## Introduction  

An important part of managing server configuration and infrastructure includes maintaining an easy way to look up network interfaces and IP addresses by name, by setting up a proper Domain Name System (DNS). Using fully qualified domain names (FQDNs), instead of IP addresses, to specify network addresses eases the configuration of services and applications, and increases the maintainability of configuration files. Setting up your own DNS for your private network is a great way to improve the management of your servers.

In this tutorial, we will go over how to set up an internal DNS server, using the BIND name server software (BIND9) on Ubuntu 16.04, that can be used by your servers to resolve private hostnames and private IP addresses. This provides a central way to manage your internal hostnames and private IP addresses, which is indispensable when your environment expands to more than a few hosts.

## Prerequisites  

To complete this tutorial, you will need the following:

* Some EC2 instances running in the same AWS Region. These will be your DNS clients.
* A new server to serve as the Primary DNS server, ns1
* (Recommended) A new server to serve as a Secondary DNS server, ns2
* Administrative access with a sudo user to the above servers.

## Example Infrastructure and Goals

For the purposes of this article, we will assume the following:

* We have two existing client servers that will be utilizing the DNS infrastructure we create. We will call these host1 and host2 in this guide. You can add as many as you'd like for your infrastructure.

* We have an additional two servers which will be designated as our DNS name servers. We will refer to these as ns1 and ns2 in this guide.

* All of these servers exist in the same AWS region. We will assume that this is the **lon1** datacenter.

* All of these servers are on the 10.0.0/16 subnet. (You will likely have to adjust this for your servers).

* All servers are somehow related to our web application that runs on "jagho.info".  

With these assumptions, we decide that it makes sense to use a naming scheme that uses "lon1.jagho.info" to refer to our private subnet or zone. Therefore, host1's private Fully-Qualified Domain Name (FQDN) will be host1.lon1.jagho.info. Refer to the following table the relevant details:

| Host | Role | Private FQDN | Private IP Address |
|---|---|---|---|
ns1 | Primary DNS Server | ns1.lon1.jagho.info | 10.0.4.5
ns2 | Secondary DNS Server | ns2.lon1.jagho.info | 10.0.4.6
host1 | Generic Host 1 | host1.lon1.jagho.info | 10.0.3.10
host2 | Generic Host 2 | host2.lon1.jagho.info | 10.0.3.11

>#### Note
>Your existing setup will be different, but the example names and IP addresses will be used to demonstrate how to configure a DNS server to provide a functioning internal DNS. You should be able to easily adapt this setup to your own environment by replacing the host names and private IP addresses with your own. It is not necessary to use the region name of the datacenter in your naming scheme, but we use it here to denote that these hosts belong to a particular datacenter's private network. If you utilize multiple datacenters, you can set up an internal DNS within each respective datacenter.  

By the end of this tutorial, we will have a primary DNS server, **ns1**, and optionally a secondary DNS server, **ns2**, which will serve as a backup.  

Let's get started by installing our Primary DNS server, ns1.

Install BIND on DNS Servers

>#### Note
>Text that is highlighted in _**bold**_ is important! It will often be used to denote something that needs to be replaced with your own settings or that it should be modified or added to a configuration file. For example, if you see something like **_host1.nyc3.example.com_**, replace it with the FQDN of your own server. Likewise, if you see _**host1_private_IP**_, replace it with the private IP address of your own server.  

On both DNS servers, **ns1** and **ns2**, update the `apt` package cache by typing:

```
sudo apt-get update
```
Now install BIND:
```
sudo apt-get install bind9 bind9utils bind9-doc
```
**IPv4 Mode**

Before continuing, let's set BIND to IPv4 mode. On both servers, edit the `bind9` systemd unit file by typing:
```
sudo systemctl edit --full bind9
```
Add "_**-4**_" to the end of the `ExecStart` directive. It should look like the following:
```
/etc/systemd/systemd/bind9.service

. . .
[Service]
ExecStart=/usr/sbin/named -f -u bind -4
```
Save and close the editor when you are finished.

Reload the systemd daemon to read the new configuration into the running system:
```
sudo systemctl daemon-reload
```
Restart BIND to implement the changes:
```
sudo systemctl restart bind9
```
Now that BIND is installed, let's configure the primary DNS server.

**Configure Primary DNS Server**

BIND's configuration consists of multiple files, which are included from the main configuration file, `named.conf`. These filenames begin with `named` because that is the name of the process that BIND runs. We will start with configuring the options file.

### Configure Options File

On **ns1**, open the `named.conf.options` file for editing:
```
sudo nano /etc/bind/named.conf.options
```
Above the existing `options` block, create a new ACL block called "trusted". This is where we will define the list of clients that we will allow recursive DNS queries from (i.e. your servers that are in the same datacenter as **ns1**). Using our example private IP addresses, we will add **ns1, ns2, host1,** and **host2** to our list of trusted clients:
```
/etc/bind/named.conf.options — 1 of 3


acl "trusted" {
        10.0.4.5;    # ns1 - can be set to localhost
        10.0.4.6;    # ns2
        10.0.3.10;  # host1
        10.0.3.11;  # host2
};

options {

        . . .
```
