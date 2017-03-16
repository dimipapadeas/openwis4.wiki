
# 1 INTRODUCTION
This document states the procedure of deploying OpenWIS® v4 as a standalone application.

### Dependencies

This approach has been tested with the following versions:

- Core GeoNetwork  version 3.2.1
- OpenWIS version 3.14.8
- OpenWIS version 4
- Build with JDK 1.8.0_121
- Apache Maven 3: version 3.2.1

OS version :
```
Red Hat Enterprise Linux Server release 7.3 (Maipo)
```

# 2 PRE-REQUISITES

Before deployment, the following modules must have been build:
	
	- Core GeoNetwork 
	- OpenWIS v3
	- OpenWIS v4

### Document assumptions

This deployment assumes that:
- All the modules have been build properly
- This document uses as workspace the folder ** /home/openwis/sources/ **

>Note: The commands which are state in this document are consistent with the Vagrant deployment approach.
	
## System preparation

Install and update all necessary packages


### Java version
	> Note: Currently the OpenWIS build is done with Java8 instead OpenWIS installation needs Java7.
	
As user
	
	cd ~
	vi .bash_profile

Comment out the  Java8 setting(used at build) and add add Java7 entry:
	
	#export JAVA_HOME=/usr/lib/jvm/jre-1.8.0
	export JAVA_HOME=/usr/lib/jvm/jre-1.7.0

Save and exit.
And then execute:
	
	source .bash_profile
  
 Verify 
	echo $JAVA_HOME

```
[openwis@openwis ~]$ source .bash_profile
[openwis@openwis ~]$ echo $JAVA_HOME
/usr/lib/jvm/jre-1.7.0

```	

## Required packages installation

As root :

Install epel package:

	rpm -ivh  https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

Install Ruby:

	sudo yum install ruby

Install Puppet:

	rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm

Update OS

	yum -y update

Create necessary folder	
	
	mkdir /home/vagrant/

Edit limits.conf
	
	vi /etc/security/limits.conf
  
Add :
 
*                soft    stack           unlimited
*                hard    stack           unlimited


***


**Reboot system**

***


## Puppet installation

	Install puppet-server

As root :

	rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm

	yum install puppet-server

	puppet resource package puppet-server ensure=latest
 
 
## Configure puppet

Edit puppet.conf

	vi /etc/puppet/puppet.conf

Where at section main: 
 Define the default name of the certificate that puppet uses:
```
  [main]

    certname = puppet 
```
 Configure to parse variables after compilation:
 ```
    parser = future
 ```
 Define following global variables (with absolute path):

 ```
    environmentpath = {Your wokrspace}/openwis4/openwis-deployment/vagrant-allinone/provisioning/ 
    default_manifest = {Your wokrspace}/openwis4/openwis-deployment/vagrant-allinone/provisioning/manifests/
    hiera_config =  {Your wokrspace}/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera.yaml
 ```

At the section agent add server's Host-name
 ```
[agent]
       server={Your server host-name}
 ```

 puppet.conf after edit must look like:
 ```
[main]
    # The Puppet log directory.
    # The default value is '$vardir/log'.
    logdir = /var/log/puppet

    # Where Puppet PID files are kept.
    # The default value is '$vardir/run'.
    rundir = /var/run/puppet

    # Where SSL certificates are kept.
    # The default value is '$confdir/ssl'.
    ssldir = $vardir/ssl

# settings
    certname = puppet
    parser = future

#openwis pp settings:
	environmentpath = /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/ 
	default_manifest = /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/manifests/
	hiera_config =  /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera.yaml

[master]
        # These are needed when the puppetmaster is run by passenger
        # and can safely be removed if webrick is used.
        #ssl_client_header = SSL_CLIENT_S_DN
        #ssl_client_verify_header = SSL_CLIENT_VERIFY

[agent]
    # The file in which puppetd stores a list of the classes
    # associated with the retrieved configuratiion.  Can be loaded in
    # the separate ``puppet`` executable using the ``--loadclasses``
    # option.
    # The default value is '$confdir/classes.txt'.
    classfile = $vardir/classes.txt

    # Where puppetd caches the local configuration.  An
    # extension indicating the cache format is added automatically.
    # The default value is '$confdir/localconfig'.
    localconfig = $vardir/localconfig

#agent
    server=openwis-test.eurodyn.com

```

###  Edit hiera.yaml
 

    vi /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera.yaml
 

Edit hiera.yaml to set datadir to point at:
`/home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera/`

Where file common.yaml is located like example:
```
---
:backends:
  - yaml

:hierarchy:
  - "common"

:yaml:
  :datadir: '/home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera/'

```


###  Edit common.yaml

As user:

Replace ear files path with the correct one:
ex:
```
$ find ~ -name openwis-management-service.ear
/home/openwis/sources/openwis/openwis-management/openwis-management-service/openwis-management-service-ear/target/openwis-management-service.ear

```

Replace all hostname values ow4dev with the proper your server's hostname


common.yaml after editing:
```

openwis::data_services::source_managementservice_ear: /home/openwis/sources/openwis/openwis-management/openwis-management-service/openwis-management-service-ear/target/openwis-management-service.ear

openwis::data_services::source_dataservice_ear:     /home/openwis/sources/openwis/openwis-dataservice/openwis-dataservice-server/openwis-dataservice-server-ear/target/openwis-dataservice.ear
openwis::portal::source_portal_war:                  /home/openwis/sources/openwis4/openwis-war/target/geonetwork.war
openwis::staging_post::source_staging_post_war:     /home/openwis/sources/openwis/openwis-stagingpost/target/stagingPost.war


# Server host Prod env
openwis::db_server_host_name:           openwis-test.eurodyn.com
openwis::data_server_host_name:         openwis-test.eurodyn.com
openwis::portal_server_host_name:       openwis-test.eurodyn.com
openwis::staging_post_server_host_name: openwis-test.eurodyn.com

```


Create production folder:

    mkdir /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/production
     
 Go to newly created folder production and create and edit file environment.conf :

    cd /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/production/environment.conf
     >environment.conf
 
Edit environment.conf, define module path variable:
 
   modulepath = /home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules

 
Install puppet stdlib
As user execute:

	puppet module install puppetlabs-stdlib --version 4.15.0


> Verify created folder..must be the same folder with openwis
```
ll /home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules/
```
The output should be something like :
``` 
drwxrwxr-x 5 openwis openwis   50 Mar 15 12:57 openwis
drwxr-xr-x 7 openwis openwis 4096 Jan 20 15:14 stdlib
```

# 3 Deploy

 
## Execute puppet 

as root:
  
```
puppet apply /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/manifests/vagrant.pp --environment=production --modulepath=/home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules/
 
```
>Notice: this command may executed within few seconds
 
``` 
puppet apply /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/manifests/openwis.pp --environment=production --modulepath=/home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules/

```

>Notice: this command may executed within few minutes. If it fails please look at the outputted error details

 
***

# Verify deployment

As user execute:

    ls /home/vagrant/touchfiles

It must contain the following files:

`data-service-deployed  db-initialised  jboss-configured  management-service-deployed`

# Access application

Open a browser and enter:

`{Your server hostname }/geonetwork/`

ex like :

`http://openwis-test.eurodyn.com/geonetwork/`
