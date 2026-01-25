# Spring Boot eKart – CI/CD Automation with Jenkins & Kubernetes

This project implements a complete **DevOps pipeline** for a Spring Boot application using **Jenkins, Docker, Nexus, SonarQube, Trivy, and Kubernetes.**
The goal is to automate the complete software delivery lifecycle — from code commit to secure deployment on Kubernetes.

### 🎯 Objective
- Build a fully automated CI/CD pipeline using **Jenkins**
- Enforce code quality & security with **SonarQube**
- Store versioned artifacts in **Nexus** Repository
- Containerize the application using **Docker**
- Scan images with **Trivy** before release
- Deploy to **Kubernetes** using manifests
- Achieve repeatable, reliable, zero-touch deployments


### 🔄 CI/CD Pipeline Workflow

![Project Diagram](./assets/diagram.png)
- Developer pushes code to **Git**
- **Jenkins** pipeline is triggered
- **SonarQube** performs static analysis
- **Maven** builds the JAR artifact
- Artifact uploaded to **Nexus**
- **Docker** image is built
- **Trivy** scans the image
- Image pushed to **registry**
- **Kubernetes** deploys the new version

```txt
Checkout → Build+Test → Sonar → OWASP → Package → Nexus → Docker → Push → Deploy
```

### 📁 Project Structure
```css
ekart-springboot/
├── docker/
│   ├── Dockerfile
├── Jenkinsfile
├── manifests/
│   ├── deployment-service.yaml
├── src/
│   ├── main/
│   └── test/
├── pom.xml
└── README.md
```

### Prerequisites
The following tools must be installed and configured before running the CI/CD pipeline:

| Tool       | Purpose                                  | Documentation                                                                |
| ---------- | ---------------------------------------- | ---------------------------------------------------------------------------- |
| **Jenkins**    | CI/CD pipeline orchestration             | [Install Jenkins](https://www.jenkins.io/doc/book/installing/)                   |
| **SonarQube**  | Static code analysis & quality gates     | [Install SonarQube](https://docs.sonarsource.com/sonarqube-server/10.8/setup-and-upgrade/install-the-server/installing-sonarqube-from-docker)               |
| **Nexus**      | Artifact repository for versioned builds | [Install Nexus](https://www.sonatype.com/blog/sonatype-nexus-installation-using-docker)                     |
| **Docker**     | Application containerization             | [Install Docker](https://docs.docker.com/engine/install/)                         |
| **Kubernetes** | Container orchestration & deployment     | [Install Kubernetes](https://kubernetes.io/docs/tasks/tools/)                     |
| **Trivy**      | Container image vulnerability scanning   | [Install Trivy](https://trivy.dev/docs/latest/getting-started/installation/) |
| **Git**        | Source code version control              | [Install Git](https://git-scm.com/install/)                           |


### ⚙️ Run Locally

**1. Build application**
```sh
mvn clean package -DskipTests
mvn spring-boot:run
```
**2. Build Docker Image**
```bash
docker build -t ekart:1.0 .
```
**3. Run the Container:**
```bash
docker run -dp 8070:8070 --name ekart ekart:1.0
```
![output](./assets/output.png)


### KIND Jenkins Configuration
Provide Jenkins user access to kubeconfig
```sh
sudo mkdir -p /var/lib/jenkins/.kube
sudo cp ~/.kube/config /var/lib/jenkins/.kube/config
sudo chown -R jenkins:jenkins /var/lib/jenkins/.kube

# Verify
sudo -u jenkins kubectl get nodes
```
Jenkins pipeline check
```groovy
stage('Kind Check') {
  steps {
    sh '''
      kind get clusters
      kubectl get nodes
    '''
  }
}
```

---

### 📚 Key Learnings
- Designing enterprise CI/CD pipelines
- Artifact management with Nexus
- Secure container workflows
- Kubernetes deployment strategies
- Quality gates in DevOps

### 🧩 Jenkins Pipeline Highlights
- Declarative pipeline
- Nexus artifact publishing
- Sonar quality gate
- Trivy security gate
- Automated Kubernetes rollout