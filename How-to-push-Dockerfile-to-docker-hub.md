1) create user on docker hub

2) `docker login --username=<user username> --email=<user email address>`

3) `docker build -t sonarqube-maven-git .`

4) `docker commit sonarqube-maven-git romani/sonarqube-maven-git`

5) `docker push romani/sonarqube-maven-git`