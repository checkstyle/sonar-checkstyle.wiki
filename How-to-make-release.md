1) Test it first !
https://github.com/checkstyle/sonar-checkstyle/wiki/How-to-test-released-binary

2) do version bump
`mvn release:preprare`

3) update release notes 
`git log --pretty=oneline --abbrev-commit`

4) make a released binary JAR
```
git checkout 3.1
mvn clean package
```

5) upload binary file and release notes to github.
Example: https://github.com/checkstyle/sonar-checkstyle/releases/tag/3.1

6) send Request For Feedback (RFF) to Sonarqube (SQ)

Request For Feedback (RFF) period on the mailing list.
At the end of the RFF, notify a SonarQube(SQ) member through the google group thread, and provide the following information:

 -   short description of the version
 -   SQ versions compatibility
 -   Changelog URL
 -   download URL

Our google group is: https://groups.google.com/forum/#!forum/sonarqube
You can directly send an email to the group by using the following email: sonarqube@googlegroups.com

Example: https://groups.google.com/forum/#!topic/sonarqube/l9sCzhjOxr8