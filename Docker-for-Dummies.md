# What is the point of the Dockerfile?

We are told that Docker provides prebuilt containers ready to go for your project. Thus far I havent managed to run more than a couple of containers without needing to custom-build them from scratch. The Dockerfile is the place to define how your container content interacts with the Docker world. Is it worth pointing out that it is not a viable build system? 

If you take the building process out of the Dockerfile to somewhere sensible where it belongs, in a script within the container being prepared, in a makefile, a rakefile, or into a proper package management or configuration system. What is left for the Dockerfile to do?

The Dockerfile defines how your container interacts with the Docker runtime, but when you actually run it using docker-compose, you again define how your container interacts with the Docker runtime. So as it turns out the Dockerfile is regretably redundant. 

Who would have thought it?

# Knowledge Capture
The good thing about existing Dockerfiles is that they capture the knowledge of how to get something running, given a clearly specified starting point. This is arguably their most useful purpose, allowing you to see how others have built things, so that you can build your own. You have to carefully assess others work for competance, security, production-readiness, but occasionally a genuine expert will divulge their production ready-secrets in their Dockerfile. This is also good for a dummy to know, except... its really hard work to get something working to the level of perfection that most of us fail to aspire to and all of us need.

As a means of documenting the delivery of a package of code into a working server, the Dockerfile has to be the most unreadable and least useful format that anyone could have devised. 

# The Outcome - A Generic Dockerfile Use it for everything
```
# A generic DockerFile
ARG FROM
FROM ${FROM}
ARG FROM
ARG BUILD_ENV=/build/default.env
ARG BUILD_SCRIPT=/build/default.sh
ARG BUILD_CLEAN="true"
ARG UID=888
ARG USER=docker
ARG ROOT=root
COPY ${ROOT}/. /
# Use a proper readable(?)/debuggable bash file!
RUN /bin/sh "${BUILD_SCRIPT}"
USER ${UID}
```
# Docker-compose Usage
```
phpfpm:
#  entrypoint: ["sh", "-c", "sleep 2073600"] # for debugging
  command: [ "php-fpm" ]
  image: phpfpm-alpine
  build: 
    context: ./php/phpfpm-alpine
    args:
      FROM: php:rc-fpm-alpine
      BUILD_ENV: /build/default.env
      BUILD_SCRIPT: /build/phpfpm-alpine+composer.sh
      BUILD_CLEAN: "false"
      UID: 889
      USER: wp
  expose:
      - "9000"
```