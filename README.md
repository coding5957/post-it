# Post-it Note web app


Java, SpringBoot, SpringMVC, Hibernate, file based H2 db


![Maven Package](https://github.com/coding5957/post-it/actions/workflows/maven.yml/badge.svg)



## To build locally...


Preqs
1. JDK 26 (https://jdk.java.net/26/)
2. Maven (https://dlcdn.apache.org/maven/maven-3/3.10.3/binaries/apache-maven-3.10.3-bin.zip)
3. Gitscm (https://git-scm.com/download/win)



Steps

- Run the maven build

	`mvn clean install`

- Execute

	`java -jar target\postit-0.0.6-SNAPSHOT.jar` 


\
Point a browser at `http://localhost:8080`


\
NOTE: *The h2 file based db post-it will be located in the current directory*
	


## To build docker image locally...


Preqs

1. As above
2. Docker (https://docs.docker.com/desktop/setup/install/windows-install/)


Steps

- Run the maven build as above

- Build docker image
	
	`docker build -t post-it .`\
	`docker images`
	
- Run the image in a container

	`docker run -d --name post-it -p 8080:8080 post-it`
	
	








