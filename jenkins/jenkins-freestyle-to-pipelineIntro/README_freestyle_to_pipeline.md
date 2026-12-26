# From Jenkins Freestyle Jobs to Pipeline Jobs

> **DevOps Bootcamp — Jenkins module**  
> Topic: Why Jenkins moved from chained Freestyle jobs to Pipeline-as-Code

## Overview

In the previous Jenkins exercise, we used a **Freestyle job** to build a Java application with Maven, run tests, build a Docker image, and publish the image to a registry such as Docker Hub or Nexus.

This lesson introduces **Pipeline jobs**, explains why they were developed, and outlines how they improve the management of multi-step CI/CD workflows.

## 1. Traditional approach: Chaining Freestyle jobs

Freestyle jobs were commonly used as standalone jobs, each performing one task. A larger workflow could be assembled by triggering the next job when the previous one completed successfully.

```text
[Run integration tests]
          |
       success
          v
[Build Java application]
          |
       success
          v
[Build Docker image]
          |
       success
          v
[Push image to registry]
```

### How jobs were chained

In the Freestyle job configuration:

1. Open **Configure**.
2. Go to **Post-build Actions**.
3. Select **Build other projects**.
4. Choose the next Freestyle job.
5. Set the triggering condition, such as successful completion.

For example, the Maven packaging job could trigger the Docker image build job, which could then trigger the image-publishing job.

## 2. Limitations of Freestyle jobs

The lecturer highlighted several limitations of building complex workflows by chaining Freestyle jobs:

- **UI-heavy configuration:** Much of the build logic had to be configured manually through Jenkins screens.
- **Dependence on plugins:** Extra functionality or conditions often required additional plugins.
- **Limited flexibility:** Each plugin exposed a fixed set of fields and actions.
- **Difficult maintenance:** Chaining many separate jobs became harder to manage as CI/CD workflows grew more complex.

These limitations became more apparent as **CI/CD practices** and **Infrastructure as Code** encouraged scripted, maintainable configurations.

## 3. Why Pipeline jobs were introduced

Jenkins Pipeline jobs allow engineers to **define the workflow using code** instead of relying primarily on GUI configuration and chains of independent jobs.

Pipeline jobs are better suited to workflows involving many stages, conditions, and integrations.

### Freestyle vs Pipeline

| Aspect | Freestyle jobs | Pipeline jobs |
|---|---|---|
| Main configuration style | Jenkins UI | Scripted pipeline definition |
| Multi-step workflow | Often chains several jobs | Can organize steps into stages in one pipeline |
| Conditional logic | Often needs plugin support | Can be expressed in pipeline code |
| Maintainability | More difficult for complex chains | Easier to track and maintain as code |
| Version control | UI configuration is not naturally stored with the application | A `Jenkinsfile` can be committed to Git |

**Key lesson:** The bootcamp will use Pipeline jobs for the remaining Jenkins workflow examples.

## 4. How Pipeline stages relate to our Java Maven project

The previous practical work covered the following operations:

1. Compile/package the Java Maven application.
2. Run tests.
3. Build the application Docker image.
4. Authenticate to a container registry.
5. Push the tagged image.

A Pipeline job can represent this workflow as distinct stages.

### Illustrative Jenkinsfile structure

> **Note:** This is a conceptual example for understanding pipeline stages. It is **not** the complete, tested deployment script from the lecture. The next lesson will cover creating a real Pipeline job.

```groovy
pipeline {
    agent any

    stages {
        stage('Build Application') {
            steps {
                echo 'Build the Java Maven application'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Execute automated tests'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Build the Docker image'
            }
        }

        stage('Push Docker Image') {
            steps {
                echo 'Authenticate and push to the registry'
            }
        }
    }
}
```

We will later replace these placeholder `echo` commands with actual Maven and Docker commands and configure credentials securely.

## 5. Nexus usage in upcoming bootcamp modules

The lecturer noted that:

- Nexus will not be used regularly in subsequent lecture modules.
- Upcoming lessons primarily use **Docker Hub** or **Amazon ECR** for container images.
- Nexus **may still be needed for the exercises at the end of the current module**.
- Students who run a dedicated DigitalOcean droplet solely for Nexus can consider deleting that server after completing the exercises to avoid unnecessary costs.

### Important note for this project

Our environment has Jenkins and other workloads on a DigitalOcean host, while Nexus is installed directly on Ubuntu. **Do not delete the entire droplet merely to remove Nexus**, because it may also host Jenkins and additional services. First verify which services and persistent data are on the server.

## 6. Practical takeaways

- Freestyle jobs helped us learn the fundamentals of Jenkins, build tools, plugins, and Docker registry publishing.
- Chained Freestyle jobs can orchestrate a workflow, but managing larger chains is cumbersome.
- Pipeline jobs make the CI/CD process easier to express and maintain as code.
- The next exercise is to **create a simple Jenkins Pipeline job** and learn how its configuration works.

## Next lesson

**Create the first Jenkins Pipeline job.** We will extend this README with the actual Jenkinsfile, configuration steps, build logs, and troubleshooting once those steps are covered in the lesson.

---

*Learning notes based on the “Freestyle to Pipeline Job” lecture and our earlier Java Maven + Docker Hub/Nexus Jenkins practice.*
