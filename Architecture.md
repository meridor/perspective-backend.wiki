## Components
Perspective consists of several applications (daemons):
* **Storage** - an in-memory storage application. Stores various information such as: a list of cloud projects, instances, images; message queues used for interaction between workers and API.
* **REST API** - standard web-application providing REST API

Perspective architecture allows to launch multiple instances of each component in different data centers. From one side this delivers **high-availability** because in case of failure in one data center Perspective continues to work using launched instances from another data centers. From the other side such approach is **scalable** because adding more worker and REST nodes increases the total number of requests per second Perspective can process.