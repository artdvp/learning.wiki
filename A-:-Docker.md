# Docker 

## check version

```sh
$ docker -v
```

## install php

```sh
$ docker pull php:7.2.0-apache
```

## check images

```sh
$ docker images
```

## docker run

```sh
$ docker run -d -p 80:80 php:7.2.0-apache
```

## docker check process

```
$ docker ps -a

CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
79a11e25d937        php:7.2.0-apache    "docker-php-entryp..."   3 minutes ago       Up 3 minutes        0.0.0.0:80->80/tcp   romantic_goodall
```

## docker remove 

```sh
$ docker rm -f romantic_goodall
```

## new run docker

```sh
$ docker run -d -p 8866:80 php:7.2.0-apache
```

## check process

```sh
docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                  NAMES
057e34236f25        php:7.2.0-apache    "docker-php-entryp..."   2 minutes ago       Up 2 minutes        0.0.0.0:8866->80/tcp   infallible_nightingale
```

## go in to bash

```sh
$ docker exec -it 057 bash
```