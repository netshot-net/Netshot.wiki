Clustering
----------

# Introduction

Starting with version 0.17, Netshot supports running in **cluster mode**. In this mode, several Netshot instances (servers) interact to load balance the tasks (snapshots, compliance checks, etc.). In case of failure of a member, the pending and tasks are automatically redistributed to other instances.

Note: Clustering requires PostgreSQL as the underlying database.

# How it works

## Roles

### Master

Among the members of a cluster, one member (and only one) is elected as **master** unit. The role of the master instance is to load balance the new tasks to the possible runners (including itself if selected as task runner). It also monitors the other members and reassigns tasks in case of failure of one of them.

The master instance is chosen at startup between the available members, based on the highest _master priority_ (100 by default, this can be customized in [Netshot configuration file](https://github.com/netfishers-onl/Netshot/wiki/Config-file-(netshot.conf)-reference)). The local instance ID is the tie breaker. There is no preemption on the master role.

### Runner

The master will distribute jobs only to the (available) instances configured with the highest _runner priority_ (100 by default). If multiple instances have the same high runner priority, then the jobs will be load balanced based of the relative weights of these instances.

For instance, if the cluster has the following members:

| Member | Master priority | Runner priority | Runner weight |
|--------|-----------------|-----------------|---------------|
| server1 | 110 | 90  | 100 |
| server2 | 100 | 100 | 80 |
| server3 | 100 | 100 | 20 |

Assuming that all servers are simultaneously started:
* server1 will be cluster master.
* About 4/5th of the tasks will be assigned to server2, 1/5th to server3.
* In case of failure of both server2 and server3, server1 will execute the tasks itself.


### Instance ID

Each instance joining the cluster requires a unique identifier. This should be set up in [Netshot configuration file](https://github.com/netfishers-onl/Netshot/wiki/Config-file-(netshot.conf)-reference)). If the configuration is missing, an ID will be automatically generated but this is not recommended as the ID could change after a restart.

## Communication between members

Cluster members exchange HA messages using PostgreSQL notification system. Thus, there is no need to open additional protocol/port on firewalls, or to install message buses or whatever.

## Database



## User Interface

Northbound interface (Web GUI, REST API) remains available on all cluster members, whatever the actual role is.

## Drivers

As of Netshot 0.17, the devices drivers are NOT automatically synchronized between the cluster members. If you install custom drivers on one instance (additional JavaScript drivers), they need to be manually copied to other instances. The synchronization status of the device drivers between cluster instances can be checked in the _Admin_ page, by looking at the driver hash of each instance member.

# Enabling cluster mode

As previously stated, this requires Netshot 0.17+ and PostgreSQL as database.

* The same version of Netshot must be deployed on the target servers, using the standard installation procedure.
* On each server, the following minimal configuration is required in `/etc/netshot.conf`:

```
netshot.cluster.enabled = true
netshot.cluster.id = [20 figures or lowercase letters unique to each server]
```
