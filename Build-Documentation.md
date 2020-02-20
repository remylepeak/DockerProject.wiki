-First, run this command to allow Ghost to listen on port 2368
$ docker run -d --name some-ghost ghost

-Next, you need to create the container. 
-Create a new directory, like my_ghost, and then create a file for the container. The following is the container you need to configure to download Ghost. Make sure to copy it correctly or you will get an error message. 

version: '3.1'

services:

  ghost:
    image: ghost:1-alpine
    restart: always
    ports:
      - 8080:2368
    environment:
      database__client: mysql
      database__connection__host: db
      database__connection__user: root
      database__connection__password: example
      database__connection__database: ghost

  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: example

-Once configured, run this command to initialize ghost. It will take some time.
$docker-compose -f stack.yml up

-Make sure to open whatever port you are using for Ghost to allow it though the firewall. In this case, it is 3268.
-Next, you can go to the Ghost webpage with http://host-ip:3268