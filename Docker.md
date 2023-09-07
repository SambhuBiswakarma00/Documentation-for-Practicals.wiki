**Installing docker**

sudo apt install docker.io


# Assignment 1
**Steps:**
1. sudo docker pull ubuntu // for pulling image from docker hub
2. sudo docker run -it -d -p 80:80 img_name/img_id // for running the container -it--> interactive terminal, -d--> run as deamon/background process, -p--> port mapping host port: container port
3. sudo docker exec -it <container_id> bash // to get inside container using shell
4. install  and start apache2
5. Check if its running on browser



# Assignment 2
**Steps:**