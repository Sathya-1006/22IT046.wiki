# 1) Docker Installation:

![image](https://github.com/user-attachments/assets/0fa09f9a-c535-4467-9c4e-42fdf1a04bd3)

# 2) DockerHub Sign up:

![image](https://github.com/user-attachments/assets/cd83eb73-aec6-4996-b2ee-441f97c7581c)

# 3) Docker version check in cmd:

## `docker version`

![image](https://github.com/user-attachments/assets/81987adb-1c14-4036-8490-23eb7b34f3f9)

# 4) To check docker images present or not:

## `docker images`

![image](https://github.com/user-attachments/assets/a71d820a-0efb-480b-a4b2-b3bd64acbef9)

# 5) To download docker image from DockerHub:

## `docker pull nginx` ---> to download the img from dockerhub, img name = nginx

## `docker images`     ----> to see the list of available images.

![image](https://github.com/user-attachments/assets/a69adff3-6c1f-4f0f-8c3a-08d080ad7032)

# 6) Pulling the image "hello-world"  from dockerhub

## `docker pull hello-world`

![image](https://github.com/user-attachments/assets/888f187a-639c-496f-8e30-fff6f51383db)

# 7) To delete the image:

## `docker rmi nginx`

## `docker rmi image_name`

-> rmi = remove image

![image](https://github.com/user-attachments/assets/773ea4b3-0439-4c07-a27a-018321fe45a1)

# 8) To run docker image:

## `docker run hello-world`

![image](https://github.com/user-attachments/assets/afd7b58f-c909-4af6-849a-7bab2b61968d)

## In docker desktop -> After running `docker run hello-world` command:

![image](https://github.com/user-attachments/assets/7b7900fa-6938-44d4-b13e-9a4445c6906a)

# 9)To view container: 

## `docker container ls`

![image](https://github.com/user-attachments/assets/8c550f4b-fbaf-4481-8a2e-5e51701296db)

## `docker ps`

![image](https://github.com/user-attachments/assets/379e2eb3-0427-4694-ae08-641144aca3be)

## `docker ps -a`

-a => show all container

![image](https://github.com/user-attachments/assets/57938453-256e-42b4-8de0-be45a932b08f)

# 10) To delete a container:

## `docker rm <container_id>`

## `docker rm 104dd5c5d5da`

![image](https://github.com/user-attachments/assets/a023c78d-5dc2-45bf-ba13-1a48a1244dcd)

## After deleting:

![image](https://github.com/user-attachments/assets/5c440462-1d20-4624-bb0a-729ea8452729)

# 11) Pulling another image:

## `docker pull docker/getting-started`

![image](https://github.com/user-attachments/assets/031b0a29-6e87-43d6-9412-581a3f83cd1f)

# To see the pulled image:

## `docker images`
or
## `docker image ls`

ls=> list

![image](https://github.com/user-attachments/assets/32a351a0-5e18-4609-94d4-a806f29f9e0b)

# 12) To run docker image in fore-ground:

    `## docker run docker/getting-started`


![image](https://github.com/user-attachments/assets/9bd31534-f661-4994-98a4-4c92be469e6d)

# 13) to run in background:

## `docker run -d docker/getting-started`

![image](https://github.com/user-attachments/assets/a052e44c-9d6e-475c-a4c2-54577b19f260)

## `docker ps -a`

## `docker ps`

![image](https://github.com/user-attachments/assets/44ea93f9-7e04-4518-be56-67142ece8c81)

# 14) To change port

## `docker run -d -p host_port:container_port`

## `docker run -d -p 46:80`


![image](https://github.com/user-attachments/assets/bb7d95d1-dc72-4f30-b698-cfa32bfefa68)

## On running `http://localhost:46`:

![image](https://github.com/user-attachments/assets/03201c35-2632-48ae-8e33-a27538591ce9)

# 15) To login and logout from docker desktop using cmd:

## `docker login`

![image](https://github.com/user-attachments/assets/8e8c1601-debb-481f-9bed-3768d5c53006)

## `docker logout`

![image](https://github.com/user-attachments/assets/36620347-f38e-4748-b23f-69350ddb5961)
