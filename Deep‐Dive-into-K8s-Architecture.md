**KUBE API SERVER**
Primary management component in K8s. kubectl reaches to API server, it authenticates the request and validates. then retrieves data from etcd cluster and responds with a request.

**FLOW of CREATION of POD**
Request is authenticated first and validated
API server creates a POD Object w/o assigning to NODE, updates the info in etcd server and updates the use that POD is created
Scheduler continuously monitors the API server, observes there is a POD with no node assigned, it identifies the right NODE to place the POD on, communicates back to API server, API server updates the info on the etcd cluster. 
API server passes the info to the kubelet in the appropriate worker node.
Kubelet then creates the POD on the node and instructs the CRI to deploy the app image. Once done, kubelet updates the info to the API server and API server updates the info on etcd cluster

kubeAPI server setup using kubeadmin
Kubeadmin deploys api server as a POD in Kube-system ns
In non-kubeadmin setup, we can inspect by viewing the kube api server service