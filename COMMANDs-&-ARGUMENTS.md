FROM UBUNTU
CMD sleep 5 / CMD ["sleep", "5"]

docker build -t ubuntu-sleeper .
docker run ubuntu-sleep