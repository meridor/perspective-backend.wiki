All configuration files for API components reside in **/etc/perspective**. The following sections describe configuration files for each component in detail.

## Storage
Main configuration file is **/etc/perspective/storage/storage.properties**. It's contains key-value pairs one by line:
```
perspective.storage.group.name=perspective
perspective.storage.group.password=perspective
perspective.storage.port=5801
```
Ech storage property starts with **perspective.storage** prefix. The following table summarizes available configuration properties, their meaning and value examples. **We omit perspective.storage prefix in the table for brevity but it's still required.** Properties having no default value are required.

| Name | Description | Default value | Example Value |
| --- | --- | --- | --- |
| group.name | Free-form storage identifier (like database name). Should be the same among storage replicas. | - | my-storage | 
| group.password | Password to access to storage | - | my-password | 
| port | Port to listen on | 5801 | 5801 | 
| interface | Interface to listen on | 127.0.0.1 | 192.168.0.1 | 
| members | Comma separated list of storage cluster hosts | 127.0.0.1:5801 | one.com:5801,two.com:5801 | 
| backup.count | Number of replicas that should store copy of the data | - | 2 | 
| ipv4only | Whether to listen only on IPv4 interface | true | true | 
| ttl.projects | Time to live for projects without update. When this time expires not updated projects are removed (evicted) from storage. | - | 3600 | 
| ttl.instances | Time to live for instances | - | 120 | 
| ttl.images | Time to live for images | - | 600 | 

## REST API

## Workers