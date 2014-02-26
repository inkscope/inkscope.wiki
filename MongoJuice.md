**MongoJuice** which provide a rest-api to read a mongoDb. A more specific server will be written later.
MongoJuice can run in a flask stand alone server or inside a apache server through wsgi.
It provides 3 methods to access the data of a mongodb.

# Extract the data
- *GET host/\<db-name\>/\<collection-name\>?depth=X*

    that returns a json format of all the object inside the given collection. Param *depth* is used to dig inside DBRef and embed the reference object directly inside the response


- *POST host/\<db-name\>/\<collection-name\>?depth=X*

    the body should contains a JSON that is used by the find function of pymongo as "spec" (see [pymongo](http://api.mongodb.org/python/current) docs). 2 modes are enabled. If the JSON matches with {"$select" : \<spec\>, "$template" : \<fields\>} the result uses the find function of mongodb with *spec* and *fields* as parameters. otherwise, all the JSON is used as *spec*.

**Simple spec**
Example: find the osd havind an id equal to 0
`POST host/ceph/osd`
`{"_id" : 0}`


As defined in mongo spec, comparator functionc can be used.
Example: find all the osd with a laggy probability greater than 0.3 
`POST host/ceph/osd`
`{"laggy_probability" : {"$gt" : 0.3}}`

Selection could be done on the embedded object
Example : find all the osds of the host  *p-sbceph13*
`POST host/ceph/osd`
`{"host.$id" : "p-sbceph13"}`


**Complex spec**
Example: Find all the osds of the host  *p-sbceph13* and only return the host and laggy probability
`POST host/ceph/osd`
`{`
`"$select" : {"host.$id" : "p-sbceph13"},`
`"$template" : {"host":1, "laggy_probability":1}`
`}`

# Format the data
- *POST host/\<db-name\>*

    the body should contains a JSON that is used to execute multiple request to pymongo. The embedded JSON describes the template of the expected response and the commands to execute to fill each field of this template: *{key : \<command\> (, key : \<command\>)\*}*

Special keys (begining with "__") can be used as working keys and will ot appear in the result. 

A command is at least defined by an action and a step (to schedule the commands)
4 command action types are available:
-- "get" :

{ "action" : "get", "step" :\<num\>, "field" : \<path to a value\>}


-- "find"
-- "findOne"
-- "agregate"