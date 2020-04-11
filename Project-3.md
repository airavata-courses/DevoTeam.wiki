## Problem statement
Implement Istio service mesh to increase Observability, Fault-tolerance and security of our system to tackle the folllowing issues we faced during Project 1 & 2:
1) During load testing using Jmeter our system would fail at around 1000 users due to improper traffic management.
2) Finding points of failures was very difficult as it would require checking logs of individual pods in the Kubernetes cluster.
3) Security was a major issue that would stop our system from being production ready. The current system is vulnerable to security threats such as Man in the middle attacks.
4) Checking the complete system behavior for different versions of the services was difficult to implement as it would require making changes in the Kubernetes deployment .yaml files to configure number of pods for a specific service.

## Proposed solution 
We wish to use Istio as a service mesh to tackle all the listed problems in the following manner:
1) Control traffic and manage incoming requests to the micro-services to increase the robustness of the overall system.
2) Gain visibility on what is deployed and observe the endpoints of our system. Use the distributed traces to pin-point system failures on replication and horizontal scaling.
3) Secure communication between the micro-services and validate the increased security layer of the system by trying attacks.
4) Validate the ease of controlled deployments using Istio as compared to Kubernetes.

## Implementation plan
1) Use sidecar proxies and evaluate the effect on the robustness of the system.
2) Use Istio's features such as Kiali, Grafana & Jaegar.
3) Use Istio's capability to incorporate TLS and validate the security effect by trying to make man in the middle attacks.
4) Demonstrate the ease with which Canary deployments are possible using Istio. 

