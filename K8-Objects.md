**Deployments**
kubectl get all

**SERVICES**

Node has an IP, POD has a different network. 

<img width="418" alt="image" src="https://github.com/user-attachments/assets/8856fa43-a999-4c9a-824d-c503ead1c118">

K8s service, listens to port on the node and forward req on NODE port to a port on the pod running the web apps, this is NODE PORT beacuse it listens to the req on the port on the NODE

**NODEPORT**:

<img width="593" alt="image" src="https://github.com/user-attachments/assets/838e0116-0754-4180-a1d7-691821ebc3b3">

<img width="593" alt="image" src="https://github.com/user-attachments/assets/0f89042e-3e1d-4e52-a3da-24562f41f57b">


**CLUSTER IP**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/aa0bb607-a3eb-46c4-b725-a160805c4253">

****LOAD-BALANCER****

<img width="599" alt="image" src="https://github.com/user-attachments/assets/6a7f6a93-340c-4782-94d1-887a6c036cd9">

**NAMESPACES**

<img width="532" alt="image" src="https://github.com/user-attachments/assets/78f55533-3d22-453e-932d-9ee628efc494">

Namespaces have their own resource quota and can be defined as below:

<img width="653" alt="image" src="https://github.com/user-attachments/assets/f67cf212-7617-4ec1-b385-edf7ac3af0f4">

