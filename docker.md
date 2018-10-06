## 核心 `docker --help`

### 镜像
* build image

  `docker build -t ryanxchen/koa-demos:v1 .`

* push image

  `docker push ryanxchen/koa-demos:v1`

* inspect image

  `docker inspect ryanxchen/koa-demos:v1`

### 容器
* 列出运行时容器`docker container ls`

  显示所有容器 `docker container ls -a`

* run container

  `docker run ubuntu:14.04 /bin/echo 'Hello world'`