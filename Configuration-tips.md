Configuration tips:
* [Security](#security)
* [Rados gateway administration](#rados-gateway-administration)
* [ceph-rest-api](#ceph-rest-api)

# Security

There's natively no security mechanism in inkscope before V1.3.

If you want to protect the access, you could use Apache access control system, aka .htaccess file.
If the example below, we have leave the access to a user named "inkscope", and to every request from hosts called "myHost1" and "myHost2". 

I you use this mechanism, you should put the host where inkscope it installed in the authorized hosts

```ApacheConf
AuthUserFile /var/www/inkscope/.htpassword
AuthName "Secured access"
AuthType Basic
<LIMIT GET POST DELETE UPDATE>
    <RequireAny>
        require user inkscope
        require host myHost1
        require host myHost2
    </RequireAny>
</LIMIT>
```

For more information on .htaccess, have a look at [Apache htaccess tutorial](http://httpd.apache.org/docs/current/howto/htaccess.html)


# Rados gateway administration

In order to manage radosgw users and buckets, you must first create a dedicated user via the radosdw-admin command line. 
```
radosgw-admin user create --uid=inkscope --display-name="Inkscope admin" \
                          --access-key=accesskey --secret=secretkey \
                          --caps="users=*;metadata=*;buckets=*"
```
or
```
radosgw-admin user create --uid=inkscope --display-name="Inkscope admin" \
                          --access-key=accesskey --secret=secretkey \
                          --system
```

accesskey and secretkey must be set in inkscope.conf file.

```Json
    "radosgw_url": "http://my-radosgw-host",
    "radosgw_admin": "admin",
    "radosgw_key": "accesskey",
    "radosgw_secret": "secretkey",
```

The "radosgw_admin" should match the ceph config parameter _rgw_admin_entry_ (default is admin)

# ceph-rest-api

inkscope needs a ceph-rest-api to be running. 

You can start a standalone instance form the command line:
    
    nohup ceph-rest-api -i admin&

A better way is to make ceph-rest-api part of the inkscope server by launching ceph-rest-api as an apache wsgi application.

You need to create a ceph user named client.restapi with caps : [mds] allow, [mon] allow * , [osd] allow *

    sudo ceph auth get-or-create client.restapi mds 'allow' osd 'allow *' mon 'allow *' > /etc/ceph/ceph.client.restapi.keyring

Then you need to add the following section in your \<cluster\>.conf:

```
[client.restapi]
    log_file = /dev/null
    keyring = /etc/ceph/ceph.client.restapi.keyring
```

After that, you need to add the following lines to your Apache inkscope.conf and **delete the lines** referring to proxy:

```ApacheConf
RewriteEngine On
RewriteRule ^/ceph-rest-api/(.*)$ /ceph_rest_api/api/v0.1/$1 [R=301,NC,L]
WSGIScriptAlias /ceph_rest_api /var/www/inkscope/inkscopeCtrl/ceph-rest-api.wsgi
<Directory "/var/www/inkscope/inkScopeCtrl">
    Require all granted
</Directory>
```

![](https://github.com/inkscope/inkscope/raw/master/documentation/ceph-rest-api-via-wsgi.png)

You need also to enable mod_rewrite module:

    a2enmod rewrite
    service apache2 restart

When this is done, you will have to modify the file /opt/inkscope/etc/inkscope.conf:

```Json
"ceph_rest_api": "ceph_rest_api_host:5000",
"ceph_rest_api_subfolder": "",
```

to

```Json
"ceph_rest_api": "inkscope_host:inkscope_port",
"ceph_rest_api_subfolder": "ceph_rest_api",
```

Don't forget to restart cephprobe.py after this.

