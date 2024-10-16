KubeAPI server exposes https svc that other componensts as well as other ext components/users to manager cluster.
It requires cert to secure comm b/w client. 

Generate a cert and key pair (apiserver.crt and apiserver.key)

ETCD SERVER
Generate a cert and key pair (etcdserver.crt and etcdserver.key)

KUBELET server
Generate a cert and key pair (kubelet.crt and kubelet.key)

_**CLIENTS**_

Can be kubectl or REST API

Admin user requires cert and keypair to authenticate to the kubeapi-server
admin.crt and admin.key

_**scheduler**_
talks to api server to look for pods to schedule, kubeapi server considers a scheduler client
scheduler.crt and scheduler.key

**_Kube-Controller_**
Talks with apiserver
controller-manager.crt and controler-manager.key

_**kube-proxy**_
Talks with apiserver
kube-proxy.crt and kube-proxy.key

<img width="545" alt="image" src="https://github.com/user-attachments/assets/4c84b151-a8ac-4eef-996e-5d9f75ea51be">


<img width="678" alt="image" src="https://github.com/user-attachments/assets/0e177bf8-4e22-44dc-925a-4c5a55a0bf9a">


**ADMIN USER**
