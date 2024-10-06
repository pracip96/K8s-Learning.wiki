K8s YAML definition consists of below and are required fields:
1) **apiVersion**: STRING
2) **kind**: STRING
3) **metadata**: DICTIONARY
4) **spec**: LIST/ARRAY (- indicates item in the LIST)

Cmd to create POD: **kubectl create -f pod-definition.yml**