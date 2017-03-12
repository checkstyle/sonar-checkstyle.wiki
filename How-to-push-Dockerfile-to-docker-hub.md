1) create user on docker hub (become part of "checkstyle" organization)

2) `docker login --username=<user username> --email=<user email address>`

3) 
At folder sonar-checkstyle/checkstyle-sonar-plugin/config do 
`docker build -t sonarqube-maven-git .`

4) `docker commit sonarqube-maven-git checkstyle/sonarqube-maven-git`

5) `docker push checkstyle/sonarqube-maven-git`


Image location - https://hub.docker.com/r/checkstyle/sonarqube-maven-git/