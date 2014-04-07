# prequisites
Inkscope needs severals other products:
* [Apache 2](http://httpd.apache.org/)
* [MongoDb](http://mongodb.org)

Download all the directories of the inkScope project to a folder of your choice

_in the following stages, we have chosen /var/www/inkscope_

# Installation

## Installation of inkscopeViz

Apache V2 is already installed

1. Choose a tcp port for inkScopeViz

    *in the following stages, we have chosen 8080*

1. Modify Apache conf file /etc/apache2/port.conf to add the following line

        Listen 8080

1. Create a virtual host named **inkScopeViz**

    in the folder */etc/apache2/sites-available* ,
    create a file *inkScopeViz.conf* with this content:

        <VirtualHost *:8080>
            ServerName  localhost
            ServerAdmin webmaster@localhost

            DocumentRoot {inkScopeViz_folder}
            <Directory "{inkScopeViz_folder}">
                Options All
                AllowOverride All
            </Directory>

            ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
            <Directory "/usr/lib/cgi-bin">
                AllowOverride None
                Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                Order allow,deny
                Allow from all
            </Directory>

            ErrorLog ${APACHE_LOG_DIR}/error.log

            # Possible values include: debug, info, notice, warn, error, crit,
            # alert, emerg.
            LogLevel warn

            ProxyRequests Off  # we don't want a "forward proxy", but only a "Reverse proxy"
            ProxyPass /ceph-rest-api/ {ceph_rest_api_url}

            CustomLog ${APACHE_LOG_DIR}/access.log combined
        </VirtualHost>

    Be sure to modify *{inkScopeViz_folder}* and *{ceph_rest_api_url}* with the appropriate values

1. Enable proxy module in Apache (if not already enabled)

        sudo a2enmod proxy_http
        sudo service apache2 restart

1. Enable InkScopeViz virtual host:

        sudo a2ensite inkScopeViz

    No need to restart Apache at this time

## Installation of inkscopeCtrl

1. install mod-wgsi for Apache

        sudo apt-get install libapache2-mod-wsgi

1. install python dependencies : pymongo and flask 0.10.1

    example for pymongo:

        sudo easy_install pymongo

    or

        sudo pip install pymongo

    if pip is not installed, 

        sudo apt-get install python-pip 

1. run *install.sh* in inkscopeCtrl directory to copy conf files in /opt/inkscope/etc

    modify /opt/inkscope/etc/inkscopeCtrl.conf to change mongoDB parameters

1. add inkscopeCtrl in */etc/apache2/sites-available/inkScopeViz.conf*. For that, insert the following lines:

        WSGIScriptAlias /inkscopeCtrl /var/www/inkscope/inkscopeCtrl/mongoJuice.wsgi
        <Directory "/var/www/inkscope/inkscopeCtrl">
            Order allow,deny
            Allow from all
        </Directory>

1. restart Apache

        sudo service apache2 restart


## Installation of InkscopeProbe
**InkscopeProbe** collects Ceph cluster metrics and host metrics and put them in a database named as the cluster and put the data in dedicated mongodb collection. The datamodel is described in datamodel.txt and datamodeloverview.odp

### Prerequisites

- a [mongodb](http://www.mongodb.org/) database
- **ceph-rest-api** active
- need package **python-dev** (on every host)

    sudo apt-get install python-dev

- need **psutil** python module (on every host)

    sudo easy_install psutil

- need **pymongo** python module (on every host)

    sudo easy_install pymongo


### Installation

run *install.sh* in inkscopeProbe directory to copy conf files in /opt/inkscope/etc and scripts in/opt/inkscope/bin

Two daemons are defined:

- sysprobe to collect system information; it must be installed on each machine running Ceph nodes (mon, mds, osd...)
- cephprobe to collect ceph cluster information; it must be installed on only one machine running  a Ceph node


### SysProbe configuration

Sysprobe collect and push the informations into a mongodb. The config file should be stored at /opt/inkscope/etc/sysprobe.conf and should look like this (json format). The unit of the refresh times is second.
    
You must adapt the values to your environment.

        {
            "mongodb_host" : 10.10.10.10,
            "mongodb_port" : 27017,
            "cluster": "ceph",
            "mem_refresh": 60,
            "swap_refresh": 600,
            "disk_refresh": 60,
            "partition_refresh": 60,
            "cpu_refresh": 60,
            "net_refresh": 30,
        }

Sysprobe is defined as a daemon:

        sysprobe.py start|stop|restart

### CephProbe configuration

A Ceph info collector (cephprobe.py) should be run on a node thant can access to ceph-rest-api and the mongodb.

The config file be stored at /opt/inkscope/etc/cephprobe.conf and should look like this (json format). The unit of the refresh times is second.

        {
            "mongodb_host" : 10.10.10.10,
            "mongodb_port" : 27017,
            "cluster" : "ceph",
            "ceph_conf": "/etc/ceph/ceph.conf",
            "ceph_rest_api": '127.0.0.1:5000',
            "status_refresh": 3,
            "osd_dump_refresh": 3,
            "pg_dump_refresh": 60,
            "crushmap_refresh": 60,
            "df_refresh": 60
        }

Cephprobe is defined as a daemon:

        cephprobe.py start|stop|restart
