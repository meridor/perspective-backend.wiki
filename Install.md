## Our PPA
Currently we support packages for Debian-based Linux distributions only. Before you proceed with package installation you need to add our package archive (PPA):
```bash
$ sudo apt-add-repository ppa:meridor/perspective
$ sudo apt-get update 
```

## API Components
In order to make API work you need to install the following components:
* Storage daemon
* REST API daemon
* One or more worker daemons

### Storage daemon
```bash
$ sudo apt-get install perspective-storage
```

### REST API daemon
```bash
$ sudo apt-get install perspective-rest
```

### Worker daemon
You need to install worker daemons for each cloud you will use. Worker daemon package names have the following naming convention: ```perspective-<cloud_name>```, where ```<cloud_name>``` - is the name of the cloud that supports current worker. E.g. to work with [Openstack](http://www.openstack.org/) you need to install **perspective-openstack** package, for [Docker](https://www.docker.com/) - use **perspective-docker** and so on.
```bash
$ sudo apt-get install perspective-openstack # Do this step for each cloud you wish to work with
```
The table below contains the full list of supported clouds:

| Cloud | Package name |
| ------------- | ----------- |
| Openstack | perspective-docker|
| Docker | perspective-openstack |

## Console client (shell)
To install shell on Debian-based Linux type:
```bash
$ sudo apt-get install perspective-shell
```
To install on Mac via [Homebrew](http://brew.sh/) type:
```bash
$ brew tap meridor/homebrew
$ brew install perspective-shell
```