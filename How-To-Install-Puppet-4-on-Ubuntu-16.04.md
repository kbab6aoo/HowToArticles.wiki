## Introduction

Puppet is a configuration management tool that helps system administrators automate the provisioning, configuration and management of a server infrastructure. Planning ahead and using config management tools like Puppet can cut down on time spent repeating basic tasks and help ensure that configurations are consistent and accurate across your infrastructure.

Puppet comes in two varieties, Puppet Enterprise and open source Puppet. Both of them run on most Linux distributions, various UNIX platforms, and Windows.

In this tutorial, we will demonstrate how to install open source Puppet 4 in a master-agent setup on Ubuntu 16.04. In this setup, the **Puppet master** server — which runs the Puppet Server software—can be used to control all your other servers, called **Puppet agent** nodes.

## Prerequisites
To follow this tutorial, you will need **three Ubuntu 16.04 servers**, each with a non-root user with `sudo` privileges.  

**One Puppet master**

One server will be the `Puppet master`. The Puppet master will run Puppet Server, which is resource intensive and requires:

* at least 4GB of memory
* at least 2 CPU cores

To manage larger infrastructures, the Puppet master will require more resources.

**Two Puppet agents**

The other two servers will be **Puppet agent nodes**, managed by the Puppet master. We'll call them `db1` and `web1`.

When these three servers are in place, you're ready to begin.

### Step 1 — Configuring /etc/hosts
Puppet master servers and the nodes they manage need to be able to communicate with each other. In most situations, this will be accomplished using DNS, either configured on an externally hosted service or on self-hosted DNS servers maintained as part of the infrastructure.

DNS is its own domain of expertise, however, even on hosted services, so in order to focus on the fundamentals of Puppet itself and eliminate potential complexity in troubleshooting while we're learning, in this tutorial we'll use the /etc/hosts file instead.

**On every machine**

On each machine, edit the `/etc/hosts` file. At the end of the file, specify the Puppet master server as follows, substituting the IP address for your Puppet master:
```
sudo nano /etc/hosts
```
```
/etc/hosts

 . . .
puppet_ip_address    puppet
 . . .
```
When you're done, save and exit.

>**Note**: 
>By default, Puppet agents will look for the Puppet master at puppet to make it easier to get Puppet set up. This means we must use the name puppet in /etc/hosts. If puppet does not resolve to the Puppet master, the agents will not be able to make contact without configuring the server value in the agent's puppet.conf.
