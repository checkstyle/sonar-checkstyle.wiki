1) create user on docker hub (become part of "checkstyle" organization)

2) At folder `sonar-checkstyle/checkstyle-sonar-plugin/config` do

`docker build -t sonarqube-maven-git .`

launch it and make sure it works
`docker run -d --name sonarqube-m-g -p 9000:9000 -p 9092:9092 sonarqube-maven-git`

3) `docker tag sonarqube-maven-git:latest checkstyle/sonarqube-maven-git:X.X-community`

4) `docker login --username=<user username> --email=<user email address>`

5) `docker push checkstyle/sonarqube-maven-git`


Image location - https://hub.docker.com/r/checkstyle/sonarqube-maven-git/