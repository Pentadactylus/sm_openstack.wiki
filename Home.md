# Home

## Prerequisites

DISCO is currently built as a Service Manager for [Hurtle](https://hurtle.it). For this, the necessary SDK has to be installed: [hurtle_cc_sdk](https://github.com/icclab/hurtle_cc_sdk). At a later version, this dependency might get removed.

## Core component installation
DISCO is accessible either over manual HTTP commands (REST interface) or over a designated dashboard, developed for the easy access of DISCO services.
* [DISCO dashboard](https://github.com/icclab/disco-dashboard)
* DISCO backend

## Configuration process
Both parts of DISCO, i.e. the backend and the dashboard, have to be configured so that they work properly. A section for each component will clarify the configuration process.

* [DISCO Dashboard Configuration](DISCO-Dashboard-Configuration)
* [DISCO Backend Configuration](DISCO-Backend-Configuration)

## Usage
At the moment, DISCO supports only create, retrieve and delete of the CRUD operations. As of now, we are not working on the "update" operation. Nevertheless, the deletion and new deployment of a computing cluster is a very fast operation in DISCO and should not take much longer than an update request.

* [Creation](Creation)
* [Retrieval](Retrieval)
* [Deletion](Deletion)

## Extending DISCO
* introduction to components
* overview over a component
* developing new components
* development patters

## Supporting services
* Hadoop
* Spark
* Jupyter
* Zeppelin