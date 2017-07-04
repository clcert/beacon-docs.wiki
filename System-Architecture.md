# Components

In terms of its architecture, the Random Beacon is fairly simple.

![Component diagram](https://github.com/clcert/random-beacon/blob/master/img/beacon_component_diagram.png)

According to the diagram, it's divided in two servers, each one of them with the following components:

## Internet-Facing Server

* **Entropy sources collector**: Module that gathers entropy from external sources (Websites, Twitter feeds, etc.)
* **Web server**: This will work in two ways: Serving the beacon page, and as a REST endpoint (i.e., for mobile applications)
* **Recent entropy sources storage**: 

## Mixer server

* **Combiner**: 
* **Random bits storage**: 
* **HSM**: 
* **RNG**: 

# Architecture edition

The architecture diagram source is the [beacon_component_diagram](../blob/master/architecture/beacon_component_diagram.graphml) file. If you want to edit the architecture diagram, use [yEd](https://www.yworks.com/products/yed), save it and then commit.


