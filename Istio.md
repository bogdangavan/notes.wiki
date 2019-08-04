Istio components: 

# 1.  Data plane
  - intercept every packet/request in the system
  - is responsible for health checking, routing, load balancing, authorization, authentication, service discovery and observability

## Components:
  1. Envoy - proxy to manage all the traffic

# 2. Control plane
  - provides policy and configuration for services in the mesh
  
## Components:
  1. Pilot - responsible for managing all microservices
  2. Mixer - responsible for precondition checking, telemetry reporting
  3. Citadel - responsible for certificate signing


 