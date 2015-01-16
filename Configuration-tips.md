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