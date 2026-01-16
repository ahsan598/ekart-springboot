# Spring Boot Shopping Cart Web App

## About

This is a demo project for practicing Spring + Thymeleaf. The idea was to build some basic shopping cart web app.

It was made using **Spring Boot**, **Spring Security**, **Thymeleaf**, **Spring Data JPA**, **Spring Data REST and Docker**. 
Database is in memory **H2**.

There is a login and registration functionality included.

Users can shop for products. Each user has his own shopping cart (session functionality).
Checkout is transactional.

## Configuration

### Configuration Files

Folder **src/resources/** contains config files for **shopping-cart** Spring Boot application.

* **src/resources/application.properties** - main configuration file. Here it is possible to change admin username/password,
as well as change the port number.

## How to run

There are several ways to run the application. You can run it from the command line with included Maven Wrapper, Maven or Docker. 

Once the app starts, go to the web browser and visit `http://localhost:8070/home`

Admin username: **admin**

Admin password: **admin**

User username: **user**

User password: **password**

### Maven Wrapper

#### Using the Maven Plugin

Go to the root folder of the application and type:
```bash
$ chmod +x scripts/mvnw
$ scripts/mvnw spring-boot:run
```

#### Using Executable Jar

Or you can build the JAR file with 
```bash
$ scripts/mvnw clean package
``` 

Then you can run the JAR file:
```bash
$ java -jar target/shopping-cart-0.0.1-SNAPSHOT.jar
```

### Maven

Open a terminal and run the following commands to ensure that you have valid versions of Java and Maven installed:

```bash
$ java -version
java version "1.8.0_102"
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)
```

```bash
$ mvn -v
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T16:41:47+00:00)
Maven home: /usr/local/Cellar/maven/3.3.9/libexec
Java version: 1.8.0_102, vendor: Oracle Corporation
```

#### Using the Maven Plugin

The Spring Boot Maven plugin includes a run goal that can be used to quickly compile and run your application. 
Applications run in an exploded form, as they do in your IDE. 
The following example shows a typical Maven command to run a Spring Boot application:
 
```bash
$ mvn spring-boot:run
``` 

#### Using Executable Jar

To create an executable jar run:

```bash
$ mvn clean package
``` 

To run that application, use the java -jar command, as follows:

```bash
$ java -jar target/shopping-cart-0.0.1-SNAPSHOT.jar
```

To exit the application, press **ctrl-c**.

### Docker

It is possible to run **shopping-cart** using Docker:

Build Docker image:
```bash
$ mvn clean package
$ docker build -t shopping-cart:dev -f docker/Dockerfile .
```

Run Docker container:
```bash
$ docker run --rm -i -p 8070:8070 \
      --name shopping-cart \
      shopping-cart:dev
```

##### Helper script

It is possible to run all of the above with helper script:

```bash
$ chmod +x scripts/run_docker.sh
$ scripts/run_docker.sh
```

## Docker 

Folder **docker** contains:

* **docker/shopping-cart/Dockerfile** - Docker build file for executing shopping-cart Docker image. 
Instructions to build artifacts, copy build artifacts to docker image and then run app on proper port with proper configuration file.

## Util Scripts

* **scripts/run_docker.sh.sh** - util script for running shopping-cart Docker container using **docker/Dockerfile**

## Tests

Tests can be run by executing following command from the root of the project:

```bash
$ mvn test
```

## Helper Tools

### HAL REST Browser

Go to the web browser and visit `http://localhost:8070/`

You will need to be authenticated to be able to see this page.

### H2 Database web interface

Go to the web browser and visit `http://localhost:8070/h2-console`

In field **JDBC URL** put 
```
jdbc:h2:mem:shopping_cart_db
```

In `/src/main/resources/application.properties` file it is possible to change both
web interface url path, as well as the datasource url.



---

# Continuous Integration & Deployment of Java App on Kubernetes

This project demonstrates how to build and deploy a **Java application** using a **CI/CD pipeline** integrated with **Jenkins**, and deploy it on a **Kubernetes cluster**. The pipeline ensures that every code commit goes through **code quality checks**, **build**, **artifact storage**, and **automated deployment** — all done seamlessly using industry-standard DevOps tools.


### 🎯 Objective

- Automate the build and deployment process using **Jenkins**.
- Perform code quality analysis using **SonarQube**.
- Store build artifacts (e.g., `JAR` files) in **Nexus** Repository Manager.
- Containerize the Java application using **Docker**.
- Deploy the Dockerized application on a **Kubernetes** cluster.
- Ensure end-to-end DevOps flow from **code to production**.


### 🛠️ Tools Used

| Tool         | Purpose                                                                 |
|--------------|-------------------------------------------------------------------------|
| Jenkins      | CI/CD automation tool                                                   |
| SonarQube    | Static code analysis and code quality check                             |
| Nexus        | Artifact repository for storing built packages (e.g., `.jar` files)     |
| Maven        | Build and dependency management for Java applications                   |
| Kubernetes   | Container orchestration for scalable application deployment             |
| Docker       | Containerization of the Java application                                |
| Trivy        | Vulnerability Scanner for Container Images                              |
| Git          | Source code version control                                             |


### 📁 Project Structure

```
jenkins-k8s-java-deployment/
├── Dockerfile
├── Jenkinsfile
├── manifests/
│ ├── deployment.yaml
│ ├── service.yaml
├── src/
│ ├── main/
│ ├── test/
└── pom.xml
```


### ⚙️ What This Project Does

- **Jenkinsfile**: Contains the steps Jenkins uses for building, testing, and deploying the application.
- **Dockerfile**: Used to create a container image of the application.
- **kubernetes/**: Holds deployment manifests for running the app on a Kubernetes cluster.
  - `deployment.yaml`: Specifies how the application pods should be deployed and managed.
  - `service.yaml`: Exposes the application inside or outside the Kubernetes cluster.
- **src/**: Contains the Java source code of the application.
- **pom.xml**: Maven configuration file for managing dependencies, plugins, and build lifecycle.

---

### 🔄 CI/CD Pipeline Workflow

![Project Diagram](/assets/processflow.png)

1. **Developer pushes code to Git**
2. **Jenkins** gets triggered by a webhook (or polling)
3. **SonarQube** scans the code for quality and vulnerabilities
4. **Maven** builds the application and generates a `.jar` file
5. Built artifact is **uploaded to Nexus Repository**
6. **Docker** builds an image using the JAR file.  
7. **Trivy** performs a security scan on the built image to detect vulnerabilities.  
8. If the scan passes, the image is pushed to **DockerHub** or a private registry. 
9. **Kubernetes** pulls the Docker image and deploys it using Deployment yamls.

---

### ⚙️ How to Run the Project Locally

> Note: These steps assume basic tools like Docker, Minikube (or any K8s cluster), and Jenkins are installed.

1. **Clone the repository:**

```bash
git clone https://github.com/ahsan598/jenkins-k8s-java-deployment.git
cd java-k8s-ci-cd
```

2. **Build with Maven:**

```bash
mvn clean install
```

3. **Run SonarQube locally (if testing locally):**

```bash
docker run -d -p 9000:9000 sonarqube
```

4. **Build Docker image:**

```bash
docker build -t yourusername/java-app:v1 .
```

5. **Deploy to Kubernetes:**

```bash
kubectl apply -f kubernetes/
```


### Deployment Setup

If you want to install Jenkins, Docker, SonarQube, etc. on your instance, please follow the [setup guide](./setup/setup.md) here.


### 📚 What I Have Learned

- Built a complete CI/CD workflow using Jenkins to automate build, test, and deployment stages.
- Packaged Java applications into Docker images and pushed them to a container registry.
- Managed Kubernetes deployments using `kubectl` and **YAML** manifests.
- Integrated Nexus Repository for artifact storage and version control.
- Implemented Git-based source control with automated pipeline triggers on commits.

---

### 🔗 Learning Resources

- [Jenkins Official Docs](https://www.jenkins.io/doc/)
- [SonarQube Quickstart](https://docs.sonarsource.com/)
- [Nexus Repository Guide](https://help.sonatype.com/repomanager3)
- [Maven in 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Docker Docs](https://docs.docker.com/)
