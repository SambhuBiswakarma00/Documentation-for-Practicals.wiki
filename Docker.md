``**Installing docker**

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
1. sudo docker commit <container_id> <new_image_name> // to save custom image from running container
2. Done as mentioned in problem statement.


# Assignment 3
**Steps:**
1. Create account on dockerhub
2. login to docker with the "sudo docker login" command using the dockerhub credentials
3. tag the image  with following format "sudo docker tag <old_img> <username/repo:tag>"
4. sudo docker push <new_image>
5. After this done as mentioned in problem statement


# Assignment 4
**Steps**
1. Create Dockerfile with following content

   `FROM ubuntu `

   `RUN apt update && apt install -y apache2 `

   `CMD [ "apache2ctl", "-D", "FOREGROUND" ]`

**NOTE:** Here are using "apache2ctl -D FOREGROUND" command instead of "service apache2 start" to run the apache2 server in foreground and not in background because if we run it in background then the container will stop immediately after starting as there is not foreground process to keep it running as our apache2 will run in background with "service apache2 start" command.

We can use "service apache start" command as well but we will have to add "tail -f /dev/null" command to keep container running in the foreground like in the below example

 `FROM ubuntu `

  `RUN apt update && apt install -y apache2 `
  
  `CMD service apache2 start && tail -f /dev/null`



# Assignment 5
**Steps:**
1. create custom index.html file
2. Docker file as below

   `FROM ubuntu`

   `RUN apt update && apt install -y apache2`

   `RUN rm /var/www/html/index.html`

   `COPY index.html /var/www/html`

   `CMD [ "apache2ctl", "-D", "FOREGROUND" ]`




# Case Study
**Steps:**
1. Follow the steps in assignment 5 to create docker image with custom files
2. push the image to docker hub
3. run the conainer with that image