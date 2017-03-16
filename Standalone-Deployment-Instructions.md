
1 INTRODUCTION

 You need a working agent/master Puppet setup.

1.1 DOCUMENT STRUCTURE
1.2 DEPENDENCIES
1.3 INSTALLATION PROCESS
1.4 MAINTENANCE PROCESS

//document system specs.. OS RAM, applciations versions

Dependencies

The example has been tested with the following versions:


Core GeoNetwork  version 3.2.1
OpenWIS version 3.14.8
OpenWIS version 4
build with JDK 1.8.0_121
Apache Maven 3: version 3.2.1

on a redhat version 
Red Hat Enterprise Linux Server release 7.3 (Maipo)
## pre-requisites
// build applications


2 PRE-REQUISITES
	
	build Core GeoNetwork 
	build OpenWIS v3
	build OpenWIS v4

Document assamptions
This example assumes that:
- All the modules have been build properly
- This domcumet workspace was /home/openwis/sources/

Note: The commands which are state in this document are consistend with the Vagrant deployment approach.
	
- Prepare System

## prepare OS
//install and update all nessesary packages



{shnapshot taken}


// reset  java
	Java version
	> Note: Currently the OpenWIS build is done with Java8 instead OpenWIS istallation needs Java7.
	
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

	
	
## Required packages installation

As root :

Install epel package

	rpm -ivh  https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

install ruby

	sudo yum install ruby

install puppet

	rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm


update 

	yum -y update

Create nessesary folder	
	
	mkdir /home/vagrant/

Edit limits.conf
	
	vi /etc/security/limits.conf
 
 
 add :
 
*                soft    stack           unlimited
*                hard    stack           unlimited


*Reboot system*



## install puppet


	Install puppet-server

As root :

	rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm

	yum install puppet-server

	puppet resource package puppet-server ensure=latest
 
 
## Configure puppet

Edit puppet.conf


	vi /etc/puppet/puppet.conf
 
 

######################################################################################################
 // [root@openwis4 resources]# cat /etc/puppet/puppet.conf
 add the bold 
 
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
        #server=openwis4.eurodyn.com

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

######################################################################################################
 
 
 
//edit hiera.yaml
// /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera.yaml

 
 Edit hiera.yaml
---
:backends:
  - yaml

:hierarchy:
  - "common"

:yaml:
  :datadir: '/home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera/'

where at : 
/home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/hiera/common.yaml
 common.yaml is located
 
 //edit common.yaml
add/edit:

AS user

//replace ear files path
find ~ -name openwis-management-service.ear

+ hostname replace       ow4dev



openwis::data_services::source_managementservice_ear: /home/openwis/sources/openwis/openwis-management/openwis-management-service/openwis-management-service-ear/target/openwis-management-service.ear

openwis::data_services::source_dataservice_ear:     /home/openwis/sources/openwis/openwis-dataservice/openwis-dataservice-server/openwis-dataservice-server-ear/target/openwis-dataservice.ear
openwis::portal::source_portal_war:                  /home/openwis/sources/openwis4/openwis-war/target/geonetwork.war
openwis::staging_post::source_staging_post_war:     /home/openwis/sources/openwis/openwis-stagingpost/target/stagingPost.war







# Server host Prod env
openwis::db_server_host_name:           openwis-test.eurodyn.com
openwis::data_server_host_name:         openwis-test.eurodyn.com
openwis::portal_server_host_name:       openwis-test.eurodyn.com
openwis::staging_post_server_host_name: openwis-test.eurodyn.com



catalog  conversion  doc  geonetwork.css  htmlCache  images  loc  META-INF  modalbox.css  resources  WEB-INF  xml  xsl  xslt
catalog  conversion  doc  geonetwork.css  htmlCache  images  loc  META-INF  modalbox.css  resources  WEB-INF  xml  xsl  xslt

// create production file

mkdir /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/production
     
// edit environment.conf		
  // GO to newaly created folder production and:

>/home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/production/environment.conf

	 >environment.conf
 
 add:
 
 modulepath = /home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules

 
Install puppet stdlib

	puppet module install puppetlabs-stdlib --version 4.15.0

 
As root 
 
## execute puppet 

 
  
//execution



systemctl restart puppet
// run  
//verify created folder..must be the same folder with openwis
ll /home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules/

 
######################################################################################################
//THE COMMAND..
 
 puppet apply /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/manifests/vagrant.pp --environment=production --modulepath=/home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules/
 
 //Notice: Finished catalog run in 1.20 seconds
 
 
puppet apply /home/openwis/sources/openwis4/openwis-deployment/vagrant-allinone/provisioning/manifests/openwis.pp --environment=production --modulepath=/home/openwis/sources/openwis4/openwis-deployment/provisioning/puppet/modules/
 
######################################################################################################


//
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Service[jboss-as]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns: org.jboss.as.cli.CliInitializationException: Failed to connect to the controller
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.as.cli.impl.CliLauncher.initCommandContext(CliLauncher.java:229)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.as.cli.impl.CliLauncher.main(CliLauncher.java:195)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.as.cli.CommandLineMain.main(CommandLineMain.java:34)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at java.lang.reflect.Method.invoke(Method.java:606)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.modules.Module.run(Module.java:260)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.modules.Main.main(Main.java:291)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns: Caused by: org.jboss.as.cli.CommandLineException: The controller is not available at 127.0.0.1:9999
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.as.cli.impl.CommandContextImpl.connectController(CommandContextImpl.java:639)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.as.cli.impl.CommandContextImpl.connectController(CommandContextImpl.java:613)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         at org.jboss.as.cli.impl.CliLauncher.initCommandContext(CliLauncher.java:227)
Notice: /Stage[main]/Openwis::Middleware::Jboss_as/Exec[set-http-port]/returns:         ... 8 more

//
######################################################################
.bash_history  .bash_logout   .bash_profile
[root@openwis-test openwis]# source .bash_profile
[root@openwis-test openwis]# echo $JAVA_HOME
/usr/lib/jvm/jre-1.7.0
######################################################################



 TODO dimi TEST 
//Verify if its ok:
 openwis4/openwis-deployment/provisioning/puppet/modules/openwis/templates/scripts/deploy-portal.sh.epp
   as_tomcat cp -r ${CONFIG_SRC_DIR}/portal/* ${PORTAL_WEBAPP_FOLDER}/WEB-INF/
 MUST also test with vagrant*/
#Comment the next line#TG change we dont need that  paste..+ test
as_tomcat cp -r ${CONFIG_SRC_DIR}/portal/* ${PORTAL_WEBAPP_FOLDER}/WEB-INF/
*/
//TODO TEST!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
BREAK POINT KAI PRINT prin ektelestei auth h entolh
as_tomcat cp -r ${CONFIG_SRC_DIR}/portal/* {PORTAL_WEBAPP_FOLDER}/WEB-INF/
*/
fail('This is a BREAKPOINT')



/tmp/provisioning/config/
       {CONFIG_SRC_DIR}/database/create-postgis-spatialindex.sql

//stop puppet
systemctl stop puppet



cat openwis.properties
openwis.data_services_base_url       = http://localhost:8180
openwis.management_services_base_url = http://localhost:8180

cat srv.xml
<?xml version="1.0" encoding="UTF-8"?>
<beans default-lazy-init="true"
        xmlns="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd" >

    <import resource="classpath*:/config-spring-geonetwork.xml"/>
    <import resource="../config-db/database_migration.xml"/>

    <bean id="nodeInfo" class="org.fao.geonet.NodeInfo">
        <property name="id" value="srv" />
        <property name="defaultNode" value="true" />
    </bean>

    <!-- Uncomment the database configuration you need to use -->
    <!--<import resource="../config-db/h2.xml"/>-->
        <!--<import resource="../config-db/jndi-postgres-postgis.xml"/>-->
        <!--<import resource="../config-db/oracle.xml"/>-->
        <!--<import resource="../config-db/mysql.xml"/> -->
        <!--<import resource="../config-db/db2.xml"/> -->
        <import resource="../config-db/postgres.xml"/>
        <!--<import resource="../config-db/sqlserver.xml"/> -->
        <!--<import resource="../config-db/postgres-postgis.xml"/> -->
</beans>


 cat config-db/jdbc.properties
jdbc.username=openwis
jdbc.password=openwis
jdbc.database=GeoNetwork
jdbc.host=openwis-test.eurodyn.com
jdbc.port=5432
jdbc.basic.removeAbandoned=true
jdbc.basic.removeAbandonedTimeout=120
jdbc.basic.logAbandoned=true
jdbc.basic.maxActive=33
jdbc.basic.maxIdle=${jdbc.basic.maxActive}
jdbc.basic.initialSize=${jdbc.basic.maxActive}
jdbc.basic.maxWait=200
jdbc.basic.testOnBorrow=true
jdbc.basic.timeBetweenEvictionRunsMillis=10000
jdbc.basic.minEvictableIdleTimeMillis=1800000
jdbc.basic.testWhileIdle=true
jdbc.basic.numTestsPerEvictionRun=3
jdbc.basic.poolPreparedStatements=true
jdbc.basic.maxOpenPreparedStatements=1200
jdbc.basic.validationQuery=SELECT 1
jdbc.basic.defaultReadOnly=false
jdbc.basic.defaultAutoCommit=false


cat config-db/postgres.xml
<?xml version="1.0" encoding="UTF-8"?>
<beans default-lazy-init="true"
        xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="
                http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        ">
    <import resource="defaultJdbcDataSource.xml" />

    <bean id="jpaVendorAdapterDatabaseParam" class="java.lang.String">
        <constructor-arg value="POSTGRESQL"/>
    </bean>

    <bean id="jdbcDriverClassName" class="java.lang.String">
        <constructor-arg value="org.postgresql.Driver"/>
    </bean>

    <bean id="jdbcURL" class="java.lang.String">
        <constructor-arg value="jdbc:postgresql://openwis-test.eurodyn.com:5432/GeoNetwork"/>
    </bean>

</beans>



Mar 14 18:01:11 openwis-test server: 2017-03-14 18:01:11,730 ERROR [ro.isdc.wro.extensions.processor.css.Less4jProcessor] - 6:36 The variable "@fa-var-database" was not declared..
@fa-var-database


Mar 14 18:01:10 openwis-test server: java.io.FileNotFoundException: /usr/share/tomcat/webapps/geonetwork/catalog/lib/style/font-awesome/less/variables.less (No such fil
/!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

ls: cannot access /usr/share/tomcat/webapps/geonetwork/catalog/lib/style/font-awesome/less/: No such file or directory


/usr/share/tomcat/webapps/geonetwork/catalog/lib/style/font-awesome/

## verify execution

//openwis test

#       modified:   openwis-deployment/provisioning/puppet/modules/openwis/templates/scripts/deploy-portal.sh.epp
#       modified:   openwis-deployment/vagrant-allinone/provisioning/hiera.yaml
#       modified:   openwis-deployment/vagrant-allinone/provisioning/hiera/common.yaml
#

#    	modified:   openwis-deployment/provisioning/puppet/modules/openwis/files/portal/config-node/srv.xml
#       modified:   openwis-deployment/vagrant-allinone/provisioning/hiera.yaml
#       modified:   openwis-deployment/vagrant-allinone/provisioning/hiera/common.yaml
#       modified:   openwis-deployment/vagrant-allinone/provisioning/manifests/vagrant.pp
#       modified:   openwis-parent/pom.xml



  cat  openwis-parent/pom.xml |grep 3.2.
                <spring.security.version>3.2.0.RELEASE</spring.security.version>
                <openwis.cgn.version>3.2.1-0</openwis.cgn.version>

    <spring.security.version>3.2.0.RELEASE</spring.security.version>
                <openwis.cgn.version>3.2.1-0</openwis.cgn.version>



>FINAL STATE!
[vagrant@ow4dev touchfiles]$ ls /home/vagrant/touchfiles
data-service-deployed  db-initialised  jboss-configured  management-service-deployed




