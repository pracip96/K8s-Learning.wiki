Welcome to the K8s-Learning wiki!

k8s Architecture
MASTER NODE, responsible for managing the cluster does the control with set of Components called Control Plane.
ETCD is a keyvalue pair that comprises info about the nodes. ETCD is a database.

Schedular identifies right node to place the container on overseeing the policies(taints/tolerations)

Controllers (REPLICATION - MANAGER)
1) Node Controller -- Responsible for onboarding new nodes
2) Replication Controller -- Maintains desired no of replicas run

KUBE-API SERVER: Responsible for orchestration in the cluster.


