## Description 

The purpose of this mission is to showcase JBoss Datagrid interaction as a highly available cloud cache.
The example application exposes an HTTP API, which provides “CRUD” endpoints to manipulate data through Create, Read, Update, and Delete operations. The API consumes and provides JSON documents which contain information about the request to be processed and the response returned from the system.

## User Problem

## Concepts & Architectural Patterns

* HTTP API

* Caching

* [Protobuf](https://github.com/google/protobuf)

* [HotRod](http://infinispan.org/docs/8.2.x/infinispan_server_guide/infinispan_server_guide.html#_hot_rod)

## Use Case
The purpose of this experience is to demonstrate how a developer can quickly implement a RealTime application using the Obsidian platform. The application is using JBossDataGrid to store the managed items. Additionally, this experience demonstrates how an application can locate and use a distributed caching service.

The experience is built upon an application to manage trains and stations.

### Prerequisites

* The user has accessed to an OpenShift instance, and is logged in (using oc login …)
* The user has selected a project in which the application is going to be deployed. This project has been given the following permissions

```
oc policy add-role-to-user view system:serviceaccount:myproject:default -n myproject
```

* The user’s project has a JBoss Data Grid installed (and running). The user has been given the credential (as OpenShift secrets). As example, creating the JDG can be done as follows:

```
oc create configmap server-configuration --from-file=./server-config.xml
oc create -f ./datagrid.yml
```

```xml
server-config.xml
```
### Performing the Use Case

### Details / Hints About Implementations

1. Client programming language ?

## Acceptance Criteria

The API manages a set of “tra”. A “fruit” has at least a name (“apple”) and an id (“1”). It may also contain other attributes. The used database is a PostGreSQL database exposed under the “my-database” service. The database name should be “my_data”.


## Approval

