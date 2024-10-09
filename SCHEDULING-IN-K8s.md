**MANUAL SCHEDULING**

This can be done by specifying NnodeName as a parameter in the spec section of the pod, pod will get scheduled to that node. But this can be done only to a new pod.
To manually schedule a POD that is already running, we need to create a binding object, mention the pod label in that binding object, send a POST  req to binding object api, with data set in json format

**kubectl replace --force -f nginx.yaml** [This is to enforce changes and apply it]

**TAINTS and TOLERATIONS**

TOLERATIONS are done at POD level
TAINTS are done at NODE level

**kubectl taint node <node_name> key=value:<effect>** [Valid values of effect are NO_SCHEDULE, PREFER_NO_SCHEDULE, NO_EXECUTE]

kubectl taint node node01 app=blue:NoSchedule

**TOLERATIONS are as below in pod definition yaml**

<img width="167" alt="image" src="https://github.com/user-attachments/assets/35422b90-e22b-4b23-b1ee-bffe6dc8987d">

Also, PODS Do Not get scheduled on MASTER Node, because the MASTER NODE has a TAINT

**GENERATION of POD YAML**

**kubectl run <pod_name> --image=<image_name> --dry-run=client -o yaml > pod_definition.yaml**