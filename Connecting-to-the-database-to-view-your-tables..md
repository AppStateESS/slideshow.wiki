# How to connect to MariaDB and View tables
## Step 1: Grab the container id for mariadb
using ```docker ps```
## Step 2: Connect to the docker container
run ```docker exec -it <CONTAINER_ID> bash```
## Step 3: Connect to mysql and select database
run ```mysql -u canopy -p```
Type in password
and select the database by typing ```USE canopy;```
## Now you're good 
To view the tables use ```SHOW TABLES;```
