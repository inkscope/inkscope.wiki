**MongoJuice** which provide a rest-api to read a mongoDb. A more specific server will be written later.
MongoJuice can run in a flask stand alone server or inside a apache server through wsgi.
It provides 3 methods to access the data of a mongodb.

# Extract the data
## Get
- *GET host/\<db-name\>/\<collection-name\>?depth=X*

    that returns a json format of all the object inside the given collection. Param *depth* is used to dig inside DBRef and embed the reference object directly inside the response

## Post
- *POST host/\<db-name\>/\<collection-name\>?depth=X*

    the body should contains a JSON that is used by the find function of pymongo as "spec" (see [pymongo](http://api.mongodb.org/python/current) docs). 2 modes are enabled. If the JSON matches with {"$select" : \<spec\>, "$template" : \<fields\>} the result uses the find function of mongodb with *spec* and *fields* as parameters. otherwise, all the JSON is used as *spec*.

### Simple spec

Example: find the osd havind an id equal to 0

`POST host/ceph/osd
{"_id" : 0}`


As defined in mongo spec, comparator functions can be used.
Example: find all the osd with a laggy probability greater than 0.3 

`POST host/ceph/osd
{"laggy_probability" : {"$gt" : 0.3}}`

Selection could be done on the embedded object.
Example : find all the osds of the host  *p-sbceph13*

`POST host/ceph/osd
{"host.$id" : "p-sbceph13"}`


### Complex spec

Example: Find all the osds of the host *p-sbceph13* and only return the host and laggy probability
`POST host/ceph/osd
{
"$select" : {"host.$id" : "p-sbceph13"},
"$template" : {"host":1, "laggy_probability":1}
}`

# Format the data
## Definition

- *POST host/\<db-name\>*

    the body should contains a JSON that is used to execute multiple request to mongo. The embedded JSON describes the template of the expected response and the commands to execute to fill each field of this template: `{key : \<command\> (, key : \<command\>)\*}`

Special keys (begining with "__") can be used as working keys and will not appear in the result. 

A command is at least defined by an action and a step number (to schedule the commands, equals to 0 by default).
4 command action types are available:

**"get"**

the action _get_ allows to access the field value of a command result already stored. 

`{ "action" : "get", "step" :\<num\>, "field" : \<path to a value\>}`

The field describes the path to access the data. As example, for a key "__k" already computed in a previous step as 

`"__k" : { "a" : 0, "b" : [{"c": "result", "d" : "value"}, {"c" : "other", "d" : "zzz"}]}`

To reach the value "result" of "c", the path is "@__k.b#0.c".

`o.field` : access to the named field.

`o#i` : o is considered as a list and i the place of the item in this list.

**"find"**

the action _find_ allows to use the find function of mongo and stores the result.
it needs the following parameters : "collection", "depth", "select" and "template".  
the formats of the "select" and "template" respect those described previously.
{ "action" : "find", "step" :\<num\>, "collection" : \<name\>, "depth" : \<num\>,  "select" : \<spec\>, "template": \<fields\>}`

**"findOne"**

This action is defined as the "find" action, but only one result is returned as one object (not as list)

**"agregate"**
TBD

## Example

Find the ip adress of the host "p-sbceph13" and find all the "uuid" of the OSD running in this host

```Json
POST host/ceph 
   {"__host" : {"step": 0, 
                "collection" : "hosts", 
                "action" : "findOne", 
                "select" : {"_id" : "p-sbceph13"}, 
                "template" : {"hostip":1}, 
                "depth" : 0
               }, 
    "ip": {"step" : 1, 
           "action":"get", 
           "field":"@__host.hostip"
          }, 
    "osds" : { "collection" : "osd", 
               "action" : "find", 
               "select" : {"host.$id" : "p-sbceph13"}, 
               "template" : {"uuid":1}, 
               "depth" : 0
             }
   }
```

here, we use a private working key "__host" to store the host object and after we use a "get" command to only extract the IP adress. The last command directly finds the list of osd running on the host "p-sbceph13".

The reponse looks like :

```Json
{
  "ip": "10.192.134.121", 
  "osds": [
          {"_id": 0, "uuid": "0c13fe17-983b-4648-a594-9479027bff90"}, 
          {"_id": 5, "uuid": "0c13fe17-983b-4648-a594-9479027bff95"}
          ]
}
```