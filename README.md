# Java Web Application CI/CD Pipeline

## Project Overview

This project demonstrates an automated CI/CD pipeline for a Java web application using Git, GitHub, Maven, Jenkins, and Apache Tomcat.

Whenever code changes are pushed to GitHub, Jenkins detects the changes through Poll SCM, builds the application using Maven, packages it into a WAR file, and deploys it to Apache Tomcat.

## Technologies Used

- **Java 21** – Application development
- **Maven** – Build automation and dependency management
- **Git & GitHub** – Version control and source code management
- **Jenkins** – CI/CD automation
- **Apache Tomcat 10** – Application server
- **Ubuntu 24.04 (WSL2)** – Development environment

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins (Poll SCM)
    |
    v
Maven Build
    |
    v
WAR File Generation
    |
    v
Apache Tomcat Deployment
    |
    v
Running Java Web Application
```

## Project Structure

```text
java-cicd-app/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/example/
        │       └── HelloServlet.java
        └── webapp/
            └── index.html
```

## CI/CD Workflow

1. Push application code to the GitHub repository.
2. Jenkins checks GitHub for source code changes using Poll SCM.
3. Jenkins checks out the latest source code.
4. Maven executes `mvn clean package`.
5. Maven generates the WAR file.
6. Jenkins copies the WAR file into the Tomcat webapps directory.
7. Tomcat deploys the application.
8. The updated application becomes accessible through the browser.

## Build Command

```bash
mvn clean package
```

## Deployment

Generated WAR file:

```text
target/java-cicd-app-1.0.war
```

Tomcat deployment directory:

```text
/var/lib/tomcat10/webapps/
```

## Application URLs

- Homepage: `http://localhost:8080/java-cicd-app-1.0/`
- Servlet: `http://localhost:8080/java-cicd-app-1.0/hello`
- Jenkins: `http://localhost:8081`

## Key Learning Outcomes

- Implemented a CI/CD workflow using Jenkins.
- Integrated GitHub with Jenkins.
- Automated Java application builds using Maven.
- Configured automatic build triggering using Poll SCM.
- Deployed a WAR application to Apache Tomcat.
- Troubleshot Jenkins deployment permissions.
- Understood the complete flow from source code changes to application deployment.

## Future Improvements

- Convert Freestyle job into a Jenkins Pipeline using Jenkinsfile.
- Integrate Docker into the CI/CD workflow.
- Deploy the application on AWS EC2.
- Add automated testing and build notifications.

## Author

**Nanda Vardhan Naidu**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: https://github.com/napanandavardhannaidu-collab
