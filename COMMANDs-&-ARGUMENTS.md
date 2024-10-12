FROM UBUNTU
CMD sleep 5 / CMD ["sleep", "5"]

docker build -t ubuntu-sleeper .
docker run ubuntu-sleep

Now, if we want to pass the seconds to sleep during runtime/dynamically, we need to define **ENTRYPOINT**

FROM UBUNTU
ENTRYPOINT ["sleep"], docker run ubuntu-sleep 10, 10 gets appended to the ENTRYPOINT

What if we do not define the sec during the cmd, it takes the cmd param value

<img width="546" alt="image" src="https://github.com/user-attachments/assets/72a55b57-7793-473b-991c-aa84bad5307f">

We can also override the existing etrypoint with the cmd line
docker run --entrypoint sleep2.0 ubuntu-sleeper 10

<img width="644" alt="image" src="https://github.com/user-attachments/assets/2abc3e19-a35c-4ef8-9836-75c960b7912f">

cmd in pod definition overrides the entrypoint in dockerfile
