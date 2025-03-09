# 1) Commit the code in the respective files:

![image](https://github.com/user-attachments/assets/6e0e5c05-7c1f-4cb4-8329-b80c881d71e4)

# 2) Screenshots and commands that you used to build the docker image.

## `docker login`

![image](https://github.com/user-attachments/assets/5a6a3294-af09-419a-9fa1-0ec75856b628)


##  Creating docker image:

`docker build -t 22it046-personal-api .`

![image](https://github.com/user-attachments/assets/62a6910d-ff32-4e46-92e8-2b8bb19da377)

## dockerhub showing docker image:

![image](https://github.com/user-attachments/assets/3952326c-1256-499b-8d63-810b1d0783f2)


## Verifying docker images:

![image](https://github.com/user-attachments/assets/7b95a3fa-fb9c-4993-9fea-3639d6038b15)

## Creating and running container:

`docker run -d -p 5550:5000 22it046-personal-api`

![image](https://github.com/user-attachments/assets/c5ce5336-347a-4320-9603-05c291762df0)

## Testing the docker container:

### `http://localhost:5550/name`

![image](https://github.com/user-attachments/assets/1e7eddf0-0297-4ac1-bc19-f0367e2d58b6)

### `http://localhost:5550/department`

![image](https://github.com/user-attachments/assets/d2dced5c-0cf9-4904-85bc-975849b8287d)

### `http://localhost:5550/register_number`

![image](https://github.com/user-attachments/assets/23ef76b3-ed53-4184-955f-c32c9476fd9f)

## Pushing image to DockerHub:

`docker push sathyapm1006/22it046-personal-api:latest`

![image](https://github.com/user-attachments/assets/d54289d5-d14b-4988-bc39-7c0e61868c0f)

# 3) Get your friend's docker image and create a compose.yml and add the screenshots and commands here.

## Testing friend's image:

![image](https://github.com/user-attachments/assets/26ed19ab-497b-4de9-991c-961037d4deec)

## compose.yml file:

![image](https://github.com/user-attachments/assets/959100c7-176f-4adc-a9f4-64f30691ecd6)

## To pull:

![image](https://github.com/user-attachments/assets/feef8b77-3c57-4fa2-b456-db17baa29a4a)

# 4) Write Dockerfile for the python file ml-model.py. Create image and push to DockerHub:

## Creating docker file for ml-model.py:

![image](https://github.com/user-attachments/assets/329a3539-e5af-493c-93cc-669f4e459f59)

## Creating a Docker image for ml-model.py:

`docker build -t sathyapm1006/22it046-ml-model -f Docker-ml .`

![image](https://github.com/user-attachments/assets/97e8bb54-e76b-446e-af4c-a3b7a0d8c544)

 
## Pushing image to dockerhub:

![image](https://github.com/user-attachments/assets/25d5577d-0754-49cc-bcfc-20e9f1f207e2)

## Image in DockerHub:

![image](https://github.com/user-attachments/assets/8d8c9a26-746c-4d6a-84d3-b7271e35ceec)

## Pulling friend's image:

`docker compose up -d`

![image](https://github.com/user-attachments/assets/9228f9e2-942a-4054-925a-c9a534838067)

## 4) Add your DockerHub username:

`sathyapm1006`

# 5) Add your DockerHub Repo screenshot with 2 images:

![image](https://github.com/user-attachments/assets/fa3079bf-ce46-4a1f-87ce-f1b5d2102deb)

