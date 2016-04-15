**Collectd and ceph plugins are needed on a single machine where ceph is installed. You can install collectd on other machines if you want to collect other metrics that Ceph's.**


#CollectD  installation 

`apt-get install collectd`

ou pour centos

`yum  install collectd` 
(vérifier que le package comporte bien le fichier getsigchld.py )

in /etc/collectd/collectd.conf, activate and desactivate plugins:

network is the minimum for our case


#collectd-ceph installation 

    wget https://github.com/inkscope/collectd-ceph/archive/master.zip

    unzip master.zip

    mkdir -p /usr/lib/collectd/plugins/ceph

    cp -p  collectd-ceph-master/plugins/* /usr/lib/collectd/plugins/ceph

add a configuration file named ceph_plugins.conf in /etc/collectd/collectd.conf.d/ with this content:

    <LoadPlugin "python">
        Globals true
    </LoadPlugin>

    <Plugin "python">
        ModulePath "/usr/lib/collectd/plugins/ceph"
        #Import "getsigchld"  #uncomment for centos
        Import "ceph_latency_plugin"
       
        <Module "ceph_latency_plugin">
            Verbose "True"
            Cluster "ceph"
            Interval "60"
        </Module>

        Import "ceph_monitor_plugin"

        <Module "ceph_monitor_plugin">
            Verbose "True"
            Cluster "ceph"
            Interval "60"
        </Module>
        
        Import "ceph_osd_plugin"

        <Module "ceph_osd_plugin">
            Verbose "True"
            Cluster "ceph"
            Interval "60"
        </Module>

        Import "ceph_pg_plugin"

        <Module "ceph_pg_plugin">
            Verbose "True"
            Cluster "ceph"
            Interval "60"
        </Module>

        Import "ceph_pool_plugin"

        <Module "ceph_pool_plugin">
            Verbose "True"
            Cluster "ceph"
            Interval "60"
            TestPool "test"
        </Module>
    </Plugin>


#InfluxDB installation

see also https://docs.influxdata.com/influxdb/v0.9/introduction/installation/#ubuntu-debian

add repository:

    curl -sL https://repos.influxdata.com/influxdb.key | apt-key add -

    source /etc/lsb-release

    echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" |  tee /etc/apt/sources.list.d/influxdb.list


installation and start:
    
    apt-get update && apt-get install influxdb

    service influxdb start


#Connection between collectd - influxDB 0.11

InfluxDB configuration to accept Collectd protocol:
in /etc/influxdb/influxdb.conf, add:

    [collectd]
      enabled = true
      bind-address = ":8096"
      database = "collectd"
      typesdb = "/usr/share/collectd/types.db"

restart influxdb:

    service influxdb restart


#create collectd database in InfluxDB:

    curl -X POST 'http://localhost:8086/db?u=root&p=root' -d '{"name": "collectd"}'

in /etc/collectd/collectd.conf, activate the network plugin :

    Loadplugin network
    .
    .
    .
    <Plugin "network">
      Server "influxdb-host-name" "8096" 
    </Plugin>

Restart collectd

    service collectd restart

verify log in /var/log/syslog

#inkscope configuration to use collectD/influxDB data
in the configuration file /opt/inkscope/etc/inkscope.conf, add a line with

    "influxdb_endpoint":"http://<influxdb-host-name>:<influxdb-port>",

restart apache

    service apache2 restart
