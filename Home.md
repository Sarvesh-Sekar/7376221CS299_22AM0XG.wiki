Welcome to the 7376221CS299_22AM0XG wiki!

# Step 1 : Created Accounts in DockerHub,LinkedIn ,GitHub etc.

# Step 2 : Install Docker Desktop and made a sign in. This  is the snapshot of  the Docker Desktop


![image](https://github.com/user-attachments/assets/da2c01d0-29fb-4749-889d-e0b2f17ff89e)

# Step 3 : Installed VS Code and made a check on the availability of the python in the Laptop. Checked the existence of python using python --version.
 ![image](https://github.com/user-attachments/assets/69b94275-d8f6-46ac-a067-bcb7250d41e6)

# Step 4 : Installed flask in gitbash and wrote a simple flask application
![image](https://github.com/user-attachments/assets/5301bb97-bc63-4add-bbe7-9ab695d9d838)


# Step 5 : Ran Docker CLI commands

##  1.docker --version(to check the version of the docker which shows Client and Server)

![image](https://github.com/user-attachments/assets/3667bc8e-0829-492f-a811-04a73b96db22)

 ## 2.docker info( to get info about docker desktop)

![image](https://github.com/user-attachments/assets/2c86b8f3-f7d2-4bc6-bc09-b5711ce2ca86)

 ## 3.docker --help

![image](https://github.com/user-attachments/assets/a638a5ec-2373-4e67-8ad4-8388048eeb73)

 ## 4.docker login
##  5 .docker logout
![image](https://github.com/user-attachments/assets/cf93bf8e-cf1f-490f-80f4-95ec51dcb43d)

 ## 6.docker search nginix
![image](https://github.com/user-attachments/assets/faa721ce-0735-4ab7-8290-82e5a0709c26)

 ## 7.docker images(for finding the images that present in docker)
![image](https://github.com/user-attachments/assets/2b2bd42d-1aec-4173-adc8-f06ff0b57485)

 ## 8.docker pull nginx (command to pull a docker image)
![image](https://github.com/user-attachments/assets/c252e2a8-ac21-4557-854a-3fedcd91e22c)

 ## 9.docker rmi sample/demo( command to remove the images)
![image](https://github.com/user-attachments/assets/5c4f2082-26e5-4cbb-9412-715847fee8e9)

 ## 10.docker ps (to list the containers)

## 11.docker ps -a
![image](https://github.com/user-attachments/assets/395ad148-0fca-4ebb-acc1-247ec2255f89)

 ## 12.docker rm (command to remove the container)

## 13.docker run -itd nginx(command to create container)
-i - interactive(should communicate)
-d - detached(run in the background)
-t - teletypewriter

![image](https://github.com/user-attachments/assets/32c2814d-4c1f-421e-9950-d41c3ad6d8a4)

## 14.docker stop d06fe287aba8f59c7f877b8498a128e38987d46f0a2712dec8a77f4a6f185ea8( to stop the running container)
![image](https://github.com/user-attachments/assets/573e048d-95ca-400c-aaf6-7dd1fd34c13b)

## 15.docker restart d06fe287aba8f59c7f877b8498a128e38987d46f0a2712dec8a77f4a6f185ea8(to restart the container)
![image](https://github.com/user-attachments/assets/3e3bead0-0ced-4c3a-8932-66d068adcbda)

## 16.docker run -itd -p 80:80 nginx( to run the container in theport 
![image](https://github.com/user-attachments/assets/b6708a97-b2fd-47d3-8d57-8cdd8fd5db39)

 ## Ran the flask application using py app.py andprint the name and roll no. in the route localhost:5000/getdetails
![image](https://github.com/user-attachments/assets/b83212ea-eee0-4005-833b-b4bee3790c38)

![image](https://github.com/user-attachments/assets/60e4fcaa-eca6-4d67-b222-8bd210bdd8da)

## 17.docker build -t sarveshsekar11/flash-hi(command used to build the Dockerfile and make it an image)
![image](https://github.com/user-attachments/assets/fdedd617-33e8-43f1-b9ea-d16e1c0e742d)

## 18.docker push sarveshsekar11/flask-hi:latest(command to push the docker image to the DockerHub)

![image](https://github.com/user-attachments/assets/255b1f23-f470-4253-b8ad-c35176b915bd)
![image](https://github.com/user-attachments/assets/9bf8d041-c9ff-40c9-bd65-5a93a2005698)


## 19.docker inspect ashwinnn/flask-check(inspect my friend's image)
![image](https://github.com/user-attachments/assets/7c96e562-a301-4b0f-80f0-4a1dcf352393)

## 20.docker exec -it 7e8257a56bb2 /bin/bash(execute it into the container)
## 21.exit (to exit from the contain)
![image](https://github.com/user-attachments/assets/0c342fa5-b5fd-40c1-9a6b-fa1ed142a8a0)


## 22.docker save -o nginx.tar nginx(to save a tar file)
![image](https://github.com/user-attachments/assets/ebf06831-b86f-44e5-8d0a-94249919b517)

## 23.docker load -i nginx.tar(to load the tar file)
![image](https://github.com/user-attachments/assets/5ee42a96-cd17-4cbe-9e72-e69cd968d534

## 24.docker rename blissful_khorana raavana
![image](https://github.com/user-attachments/assets/6c429110-e605-418a-9883-4f4b1919b91e)

## 25.docker history ashwinnn/flask-check(command to check the history of the image)
![image](https://github.com/user-attachments/assets/1b79639e-33f3-4e32-bbe2-899665af9649)

DOCKER PULL : 
I have pulled mokesh express image
![image](https://github.com/user-attachments/assets/47114b55-1491-4c6d-a1e9-484cfadd37fb)



3 DOCKERIZING THE MACHINE LEARNING MODEL : 
![image](https://github.com/user-attachments/assets/73cadc25-fae5-4282-b832-4bff152bb57b)
![image](https://github.com/user-attachments/assets/f1ded27d-c3cf-4be8-86ac-eb99c7430d04)


![image](https://github.com/user-attachments/assets/2e42f48c-eef2-4bb1-a577-6e26c7767af6)
![image](https://github.com/user-attachments/assets/ee76b131-5c35-42f0-912c-04771c2c5830)
![image](https://github.com/user-attachments/assets/900fcc4c-265f-4fcc-8002-4b59c18c6b17)








