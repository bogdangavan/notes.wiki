Pillars of cloud native applications:

1. Operational Excellence - build, measure and learn -> DevOps
 * automate everything - cloud automation goes in hand with Infrastructure as Code (IaC)
 * monitor everything 
 * document everything
 * make incremental changes 
 * design for failure

2. Security - defense-in-depth -> security controls are implemented throughout your architecture
3. Reliability and availability 
4. Scalability and cost

Versioning approaches: 
1. Global versioning
2. Resource versioning
3. Mime-based approach

Semantic Versioning(major.minor.patch):
1. major is increased when API-incompatible changes are done
2. minor is increased when backward-compatible features are added
3. patch is increased when backward-compatible fixes are done

# Service Communication
Protocols: 
1. HTTP
2. WebSockets
3. HTTP/2
4. gRPC

Messaging protocols:
1. STOMP
2. WAMP
3. MQTT
4. AMQP

# Gateway
1. Routing - one of the most common functions of a gateway. 
2. Aggregation - can act as an aggregator- takes one request from the client and makes multiple requests to backend services. 
- reduces the traffic between client and services
3. Offloading - takes different functionality from individual services and do them at the gateway level as:
* Authentication and authorization
* Rate limiting, retry policies, circuit breaking
* Caching
* SSL offloading
* Logging and monitoring

Tested solutions: NGINX, HAProxy, Envoy. All are reverse proxies that offer load balancing, SSL and routing.


 
