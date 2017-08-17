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
The purpose of this experience is to demonstrate how a developer can quickly implement an that application is using JBossDataGrid to store the managed items. Additionally, this experience demonstrates how an application can locate and use a distributed caching service.

The experience is built upon an application to manage trains and stations.

### Prerequisites

* The user has accessed to an OpenShift instance, and is logged in (using oc login …)
* The user has correctly configured KUBE_PING. By default KUBE_PING is the pre-configured and supported protocol. For KUBE_PING to work :
  * The `OPENSHIFT_KUBE_PING_NAMESPACE` variable must be configured. This is the clustering project namespace. Example: myproject 
  * The `OPENSHIFT_KUBE_PING_LABELS` variable must be configured. This is the clustering labels selector. Example: application=eap-app
  * Authorization must be granted to the service account the pod is running under to be allowed to Kubernetes' REST api.
```
oc policy add-role-to-user view system:serviceaccount:$(oc project -q):default -n $(oc project -q)
oc policy add-role-to-user view system:serviceaccount:$(oc project -q):eap-service-account -n $(oc project -q)
```

* The user’s project has a JBoss Data Grid Cluster installed (and running). As example, creating the JDG can be done as follows:

```
oc new-app --name=appName \
--image-stream=jboss-datagrid71-openshift \
-e INFINISPAN_CONNECTORS=hotrod \
-e CACHE_NAMES=default
```

### Performing the Use Case

### Details / Hints About Implementations

1. Client programming language ?

## Acceptance Criteria

The API manages a set of “tra”. A “fruit” has at least a name (“apple”) and an id (“1”). It may also contain other attributes. The used database is a PostGreSQL database exposed under the “my-database” service. The database name should be “my_data”.


## Approval

