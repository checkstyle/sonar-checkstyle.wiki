*Requirements*: 64 bit OS. 32 bit will end instantly with no error to be found.

0) Build sonar plugin
`mvn clean package`

1) Launch Sonar in Docker

if already run sonar in docker:
`docker start sonarqube`

if no sonarqube container:
Latest: `$ docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 sonarqube`

Min dep: `$ docker run -d --name sonarqube-5.6.4 -p 9000:9000 -p 9092:9092 sonarqube:5.6.4`
```
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                                            NAMES
0258089f3c31        sonarqube           "./bin/run.sh"      3 minutes ago       Up 3 minutes        0.0.0.0:9000->9000/tcp, 0.0.0.0:9092->9092/tcp   sonarqub
```

1.1)  Log into [http://localhost:9000/updatecenter/available](http://localhost:9000/updatecenter/available) and install checkstyle . Do restart.

1.2) After restart create new profile , make is default, activate all checks that are changed in new checkstyle release.

1.3) do validation of code by `mvn sonar:sonar`.
It is better to have some violations from activated rules.

2) build upgraded to new checkstyle plugin and copy resulted file to docker container

```
$ mvn clean package
......
$ docker exec sonarqube rm -rf /opt/sonarqube/extensions/plugins/checkstyle-sonar-plugin-4.0.jar
$ docker cp checkstyle-sonar-plugin/target/checkstyle-sonar-plugin-4.1-SNAPSHOT.jar sonarqube:/opt/sonarqube/extensions/plugins
```

3) restart docker

```
$ docker stop sonarqube && sleep 5 && docker start sonarqube
```

4) recheck New Rules at [http://localhost:9000/coding_rules#languages=java|repositories=checkstyle](http://localhost:9000/coding_rules#languages=java|repositories=checkstyle)
, activate Rules.
![sonar in docker](https://github.com/checkstyle/resources/raw/master/img/sonar-wiki/sonar-in-docker.PNG)
Login: admin/admin

In case problems, login by ssh: `docker exec -i -t sonarqube /bin/bash`

4.1)
Activate some Checkstyle rules (all of them are not active by default)

5) try to run on some sources

`$ mvn sonar:sonar`

6) Recheck results at [http://localhost:9000/dashboard/index/1](http://localhost:9000/dashboard/index/1)

---------------------

useful command for repetitive executions:
`mvn clean package && docker cp checkstyle-sonar-plugin/target/checkstyle-sonar-plugin-4.1-SNAPSHOT.jar sonarqube:/opt/sonarqube/extensions/plugins && docker stop sonarqube && sleep 5 && docker start sonarqube`

Remove old jar from container:
```
docker start sonarqube
docker exec sonarqube rm -rf /opt/sonarqube/extensions/plugins/checkstyle-sonar-plugin-4.2-SNAPSHOT.jar
```

get logs from not running contianer:
```
docker cp sonarqube:/opt/sonarqube/logs/sonar.log /tmp && less /tmp/sonar.log 
docker cp sonarqube:/opt/sonarqube/logs/web.log /tmp && less /tmp/web.log
```

view docker log:
````
journalctl -u docker.service
````