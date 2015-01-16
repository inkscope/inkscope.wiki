Configuration tips:
* [Security](#security)
* [Rados gateway administration](#rados-gateway-administration)

# Security

There's natively no security mechanism in inkscope.

If you want to protect the access, you could use Apache access control system, aka .htaccess file.
If the example below, we have leave the access to a user named "inkscope", and to every request from hosts called "myHost1" and "myHost2". 

I you use this mechanism, you should put the host where inkscope it installed in the authorized hosts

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

For more information on .htaccess, have a look at [Apache htaccess tutorial](http://httpd.apache.org/docs/current/howto/htaccess.html)


# Rados gateway administration

In order to manage radosgw users and buckets, you must first create a dedicated user via the radosdw-admin command line. 

    radosgw-admin user create --uid=inkscope --display-name="Inkscope admin" \
                              --access-key=accesskey --secret=secretkey \
                              --caps="user=*;metadata=*;bucket=*"

accesskey and secretkey must be set in inkscope.conf file.

    "radosgw_url": "http://my-radosgw-host",
    "radosgw_admin": "admin",
    "radosgw_key": "accesskey",
    "radosgw_secret": "secretkey",
 
The "radosgw_admin" should match the ceph config parameter _rgw_admin_entry_ (default is admin)

