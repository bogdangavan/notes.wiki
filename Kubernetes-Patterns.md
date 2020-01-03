# Multi-Container Patterns 
1. Init container - initialization logic before main application containers. 
All init containers are executed in a sequence, one by one and all of them have to terminate successfully before the app containers are started. App containers are running in parallel and the startup order doesn't matter.
2. Sidecar - extends the functionality of another container
3. Adapter - standardizes and normalizes application output read by external monitoring service
4. Ambassador - proxy for main application container