**MANUAL SCHEDULING**

This can be done by specifying NnodeName as a parameter in the spec section of the pod, pod will get scheduled to that node. But this can be done only to a new pod.
To manually schedule a POD that is already running, we need to create a binding object, mention the pod label in that binding object, send a POST  req to binding object api, with data set in json format

**kubectl replace --force -f nginx.yaml** [This is to enforce changes and apply it]