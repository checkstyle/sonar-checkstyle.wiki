1) create user on docker hub (become part of "checkstyle" organization)

2) At folder `sonar-checkstyle/checkstyle-sonar-plugin/config` do

`docker rm sonarqube-m-g`

`docker build -t sonarqube-maven-git .`

launch it and make sure it works
`docker run -d --name sonarqube-m-g -p 9000:9000 -p 9092:9092 sonarqube-maven-git`

recheck that service is up - http://localhost:9000/about

do commit of Dockerfile , and store commit SHA for tag creation (see next step)

git add .
git commit -m "config: update sonarqube base image to 7.7-community"
git push origin master
git rev-parse --short HEAD
docker tag sonarqube-maven-git:latest checkstyle/sonarqube-maven-git:7.7-community-8c1737e
docker login --username=romani



3) `docker tag sonarqube-maven-git:latest checkstyle/sonarqube-maven-git:X.X-community-<SHA>`

4) `docker login --username=<user username>`

5) `docker push checkstyle/sonarqube-maven-git`


Image location - https://hub.docker.com/r/checkstyle/sonarqube-maven-git/