All configuration files for API components reside in **/etc/perspective**. The following sections describe configuration files for each component in detail.

## Storage
Main configuration file is **/etc/perspective/storage/storage.properties**. It's contains key-value pairs one by line:
```
perspective.storage.group.name=perspective
perspective.storage.group.password=perspective
perspective.storage.port=5801
```
The following table summarizes available configuration properties, their meaning and value examples. Properties having no default value are required.

| Name | Description | Default value | Example Value |
| --- | --- | --- | --- |
| perspective.storage.group.name | Free-form storage identifier (like database name). Should be the same among storage replicas. | - | my-storage | 
| perspective.storage.group.password | Password to access to storage | - | my-password | 
| perspective.storage.port | Port to listen on | 5801 | 5801 | 
| perspective.storage.interface | Interface to listen on | 127.0.0.1 | 192.168.0.1 | 
| perspective.storage.members | Comma separated list of storage cluster hosts | 127.0.0.1:5801 | one.com:5801,two.com:5801 | 
| perspective.storage.backup.count | Number of replicas that should store copy of the data | - | 2 | 
| perspective.storage.ipv4only | Whether to listen only on IPv4 interface | true | true | 
| perspective.storage.ttl.projects | Time to live for projects without update. When this time expires not updated projects are removed (evicted) from storage. | - | 3600 | 
| perspective.storage.ttl.instances | Time to live for instances | - | 120 | 
| perspective.storage.ttl.images | Time to live for images | - | 600 | 

## REST API

## Workers