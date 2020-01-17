Welcome to the zoo wiki!

`zoo` is a project that I started as a means to develop a series of interconnected cloud-native polyglot applications for the purpose of deploying the lot into a Kubernetes cluster enabled with Istio. All of the services contained in the series will be designed for inclusion in the Istio service mesh. The following design decisions were made: 

* Kubernetes 1.16+ (on IBM Cloud Kubernetes Service aka IKS)
* Istio 1.4.3+
* mTLS enabled mesh-wide
* North/South traffic into/out of the mesh will be via a LoadBalanced IngressGateway
* Kiali will be used for obervability / ad-hoc mesh updates (e.g. changing traffic weighting/routing rules)

The rest of the pages in this wiki denote the residents of the zoo (the constituent mesh participants)