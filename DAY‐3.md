Start the docker desktop

# 1) Creating Dockerfile:

![image](https://github.com/user-attachments/assets/f95a46f3-ce6c-4dd0-a965-e723385efcfa)

# 2) To create a docker image:

Syntax - `docker build -t dockerhub_username.docker .`

## `docker build -t sathyapm1006/22it046-docker .`


![image](https://github.com/user-attachments/assets/536e99aa-2fde-430c-a78c-52fd01c627b4)

# 3) Docker login:

## `docker login`

## `docker images`

![image](https://github.com/user-attachments/assets/cb73aa26-d999-4182-a842-a0fd041f9e84)

![image](https://github.com/user-attachments/assets/477cdd8b-d9d3-4cd1-af7c-4f2f5745ca22)

# 4) To push created images to docker hub:

Syntax => `docker push image_name-docker`

`docker push sathyapm1006/22it046-docker`

![image](https://github.com/user-attachments/assets/66c49c45-3009-4781-afaa-b6e6491afb3d)

![image](https://github.com/user-attachments/assets/12dad790-34ee-4f50-9fb4-221759550d86)

# 5) Create compose.yml file in the same directory:

![image](https://github.com/user-attachments/assets/2125fef2-22e6-41f1-9efe-85094edf65c9)

# 6)To see images in docker desktop, 

=> my images will be in images-> hub repository, 

=> all images can be found in images-> local.

![image](https://github.com/user-attachments/assets/605eb525-f6ef-4660-af33-bc11ee2056c2)

# 7) To pull images

## `docker compose up`

![image](https://github.com/user-attachments/assets/6fabf9d4-e5f0-422e-8d7c-aa141d2c68b5)

# 8) To run in background:

## `docker compose up -d`

![image](https://github.com/user-attachments/assets/62f04e50-479c-48c1-ba62-ee1c232fbddb)

# 9) To run pulled image:

image-1 - megha's image

## localhost:5001/details

5001=> port number set in compose.yml file.

![image](https://github.com/user-attachments/assets/f2687e65-9247-4aa2-beba-213ba3fd897c)

image-2 - naga's image

## localhost:5002/details

![image](https://github.com/user-attachments/assets/36e52cb5-bec9-45dd-af8e-91eac2d1c785)


![image](https://github.com/user-attachments/assets/de74afa8-a823-4a00-8b92-bc07ecf2120f)
