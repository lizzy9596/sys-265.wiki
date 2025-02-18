
 Docker Project 

## Parts
1. Introduction

## Introduction
For this project I decided to run mongoDB with docker compose following this documentation: [docker compose and MongoDB](https://www.bmc.com/blogs/mongodb-docker-container/)

Before I started the lab I made sure that docker was running and compose was installed.

## Installation
I first created the directory for MongoDB with the command `mkdir -pv mongodb/database`. I then went into the directory and created the following _docker-compose.yml_ file [mongoConfigure.txt](https://github.com/user-attachments/files/18852159/mongoConfigure.txt).
I adjusted with my own configurations : 

![{B0E7B164-30E7-4853-9B17-76298C785B5F}](https://github.com/user-attachments/assets/944cb470-1497-4961-a74e-caec52ea87f2)

## Starting the container

I then was able to install using `sudo docker-compose up -d`. 

![{C4C4F3A5-CF2A-4E7A-8EF7-36A9C9D1A9BB}](https://github.com/user-attachments/assets/e76dab8a-e620-4f01-b21a-33d5f3bd1609)

I then verified the container is running by using `sudo docker ps -a` .

## Using the container 

To start I needed to open the MongoDB container `sudo docker exec -it mongodb bash` . 