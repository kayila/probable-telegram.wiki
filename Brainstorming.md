## FaaS thing

### Terminology

...

### Components

* Gateway &mdash; dispatches requests to certain functions, forking a new process for each request.
* Metric reporter (not enabled by default) &mdash; the gateway can optionally call a function that stores metrics.
  - This function should _not_ be externally accessible.
  - There should be a way to view the metrics, but this will vary based on the function used to store them.

### Load balancing

There should be something that load balances between multiple instances of a single function.
This could potentially be handled by Docker Swarm. If not, it could potentially be handled by the same nginx instance as the gateway.

### Authentication

You can put the load balancer/gateway behind another nginx server which provides authentication. This could potentially be done via \[TODO: GET INFORMATION FROM NOTES AND OTHER PROJECTS\].