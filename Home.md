# Problem

Jenkins is used to build software in enterprise firms. However providing a 100% available Jenkins instance is a challenge.

eBay had solved this problem https://youtu.be/VZPbLUJnR68 using Mesos. However Mesos's components are prone to failure. 

This project would be an open source first CI-API to provide jenkins experience for enterprise with following attributes

1. on demand
2. reliable
3. resource-efficient

## On Demand - How?

Using Mesos + Aurora to spin off Jenkins containers [Docker for now]

## Reliable - How?

MAZ(Mesos+Aurora+Zookeeper) would provide Jenkins Resilience
MAZ on Kubernetes will provide MAZ Resilience.

## Resource Efficient - How?

If a Jenkins instance isn't building anything, it would be hibernated and restored on demand.


