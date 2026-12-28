> **Unmaintained.** These plugins need MongoDB's HTTP interface, which was removed in MongoDB 3.6, and Python 2.
> For newer versions, see the pymongo-based plugins in [munin-monitoring/contrib](https://github.com/munin-monitoring/contrib/tree/master/plugins/mongodb).


Munin Plugins for MongoDB
============

Plugins
----------
* mongo_ops   : operations/second
* mongo_mem   : mapped, virtual and resident memory usage
* mongo_btree : btree access/misses/etc...
* mongo_conn  : current connections
* mongo_lock  : write lock info  

Requirements
-----------
* simplejson or python >= 2.6
* MongoDB 1.4+ 



