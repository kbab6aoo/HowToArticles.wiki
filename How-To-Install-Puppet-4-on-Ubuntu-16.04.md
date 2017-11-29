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

### Step 2 — Installing Puppet Server
Puppet Server is the software that pushes configuration from the Puppet master to the other servers. It runs only on the Puppet master; the other hosts will run the Puppet Agent.

>**Note**: 
>The Ubuntu package manager does contain packages for Puppet, but many administrators need to manage multiple operating systems and versions. In this case, working with the official Puppet Labs repositories can simplify administration by allowing you to maintain the same Puppet version on all systems.

We'll enable the official Puppet Labs collection repository with these commands:
```
puppet$ curl -O https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb
puppet$ sudo dpkg -i puppetlabs-release-pc1-xenial.deb
puppet$ sudo apt-get update
```
When `apt-get update` is complete, ensuring that we'll be pulling from the Puppet Labs repository, we'll install the `puppetserver` package:
```
puppet$ sudo apt-get install puppetserver
```
Press `Y` to proceed. Once installation is complete, and before we start the server, we'll take a moment to configure the memory.

**Configure memory allocation**

By default, Puppet Server is configured to use 2 GB of RAM. You can customize this setting based on how much free memory the master server has and how many agent nodes it will manage.

To customize it, open /etc/default/puppetserver:
```
puppet$ sudo nano /etc/default/puppetserver
```
Then find the `JAVA_ARGS` line, and use the `-Xms` and `-Xmx` parameters to set the memory allocation. We'll increase ours to 3 gigabytes:
`/etc/default/puppetserver`
```javascript
JAVA_ARGS="-Xms3g -Xmx3g -XX:MaxPermSize=256m"
```
Save and exit when you're done.

**Open the firewall**

When we start Puppet Server, it will use port 8140 to communicate, so we'll ensure it's open:
```
puppet$ sudo ufw allow 8140
```
Next, we'll start Puppet server.

**Start Puppet server**

We'll use `systemctl` to start Puppet server:
```
puppet$ sudo systemctl start puppetserver
```
This will take some time to complete.

Once we're returned to the command prompt, we'll verify we've succeeded since `systemctl` doesn't display the outcome of all service management commands:
```
puppet$ sudo systemctl status puppetserver
```
We should see a line that says "active (running)" and the last line should look something like:
```
Output
Dec 07 16:27:33 puppet systemd[1]: Started puppetserver Service.
```
Now that we've ensured the server is running, we'll configure it to start at boot:
```
puppet$ sudo systemctl enable puppetserver
```
With the server running, now we're ready to set up Puppet Agent on our two agent machines, `db1` and `web1`.



