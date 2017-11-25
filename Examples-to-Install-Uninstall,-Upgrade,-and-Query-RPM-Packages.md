RPM command is used for installing, uninstalling, upgrading, querying, listing, and checking RPM Packages on your Linux System.  

RPM stands for Red Hat Package Manager.

With root privilege, you can use the rpm command with appropriate options to manage the RPM software packages.

In this article, let us review 15 practical examples of rpm command.

Let us take an rpm of Mysql Client and run through all our examples.

**1. Installing a RPM package Using rpm -ivh**  
RPM filename has packagename, version, release and architecture name.

For example, In the MySQL-client-3.23.57-1.i386.rpm file:  

* MySQL-client – Package Name
* 3.23.57 – Version
* 1 – Release
* i386 – Architecture

When you install a RPM, it checks whether your system is suitable for the software the RPM package contains, figures out where to install the files located inside the rpm package, installs them on your system, and adds that piece of software into its database of installed RPM packages.

The following rpm command installs Mysql client package.
```
# rpm -ivh  MySQL-client-3.23.57-1.i386.rpm
Preparing...                ########################################### [100%]
   1:MySQL-client           ########################################### [100%]
```
rpm command and options:  

* -i : install a package
* -v : verbose
* -h : print hash marks as the package archive is unpacked

You can also use [dpkg on Debian](http://www.thegeekstuff.com/2010/06/install-remove-deb-package/), [pkgadd on Solaris](http://www.thegeekstuff.com/2010/06/install-remove-sparc-packages/), [depot on HP-UX](http://www.thegeekstuff.com/2010/06/install-remove-depot-packages/) to install packages.  

**2. Query all the RPM Packages using rpm -qa**  

You can use rpm command to query all the packages installed in your system.
```
# rpm -qa
cdrecord-2.01-10.7.el5
bluez-libs-3.7-1.1
setarch-2.0-1.1
.
.
```
* -q query operation
* -a queries all installed packages

To identify whether a particular rpm package is installed on your system, combine rpm and grep command as shown below. Following command checks whether cdrecord package is installed on your system.
```
# rpm -qa | grep 'cdrecord'
```
**3. Query a Particular RPM Package using rpm -q**  
The above example lists all currently installed package. After installation of a package to check the installation, you can query a particular package and verify as shown below.



