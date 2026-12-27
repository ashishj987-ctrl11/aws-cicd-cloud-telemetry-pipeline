## 🚀 End-to-End CI/CD Pipeline Architecture

This project implements a fully automated **Continuous Integration and Continuous Deployment (CI/CD)** pipeline on AWS using **AWS CodePipeline**, **AWS CodeBuild**, and **AWS CodeDeploy** to deploy a containerized Python Flask telemetry application onto **Amazon EC2**.

### Pipeline Stages
1. **Source (`GitHub`):** Pushing code to the `main` branch automatically triggers `cloud-telemetry-cicd-pipeline`.
2. **Build / CI (`AWS CodeBuild`):** Uses `buildspec.yml` to install dependencies, run automated unit tests (`test_app.py`), build the Docker image from `Dockerfile`, and push the image to container registry / package deployment artifacts.
3. **Deploy / CD (`AWS CodeDeploy`):** Uses `appspec.yml` and lifecycle hook scripts (`stop_container.sh` and `start_container.sh`) to gracefully stop the previous container and launch the updated container on the `cloud-telemetry-server` EC2 instance (port `5000`).

### Verification & Health Checks
Once deployment succeeds, the live application is verified across three endpoints:
* `/` — Live Cloud Telemetry Dashboard
* `/health` — Application health check endpoint
* `/api/info` — Runtime and instance metadata endpoint



<img width="1775" height="916" alt="image" src="https://github.com/user-attachments/assets/81e13e62-e805-41e5-aa79-0d18b0532bf6" />
<img width="1381" height="586" alt="image" src="https://github.com/user-attachments/assets/30a23ccc-3c2e-40a0-ae67-880bc8345dd4" />
<img width="1222" height="377" alt="image" src="https://github.com/user-attachments/assets/c526f049-04eb-4f4e-b45c-f55e4468a48c" />

## System Architecture

```mermaid
flowchart LR
    Dev[Developer Push] -->|GitHub App Webhook| GH[GitHub Repository]
    GH -->|Source Stage| CP[AWS CodePipeline]
    CP -->|Build Stage| CB[AWS CodeBuild]
    SSM[(AWS Systems Manager<br/>Parameter Store)] -.->|Encrypted Secrets| CB
    CB -->|1. pytest Unit Tests| CB
    CB -->|2. Docker Build & Push| DH[(DockerHub Registry)]
    CP -->|Deploy Stage| CD[AWS CodeDeploy]
    CD -->|Lifecycle Hooks| EC2[Amazon EC2 Ubuntu 24.04<br/>Docker Runtime :5000]
    DH -.->|Pull Latest Image| EC2
```
```
aws-cicd-cloud-telemetry-pipeline/
├── README.md
├── app.py               # Multi-route Flask telemetry microservice & UI dashboard
├── test_app.py          # Automated pytest unit test suite
├── requirements.txt     # Pinned Python dependencies (Flask==3.0.3)
├── Dockerfile           # Lightweight python:3.11-slim container definition
├── buildspec.yml        # AWS CodeBuild CI instructions (test, build, push)
├── appspec.yml          # AWS CodeDeploy CD instructions & file permissions
├── start_container.sh   # Pulls latest DockerHub image and runs container on port 5000
└── stop_container.sh    # Idempotent cleanup of previous running container
```

# Step-by-Step CI/CD Setup Guide

## Set Up GitHub Repository

The first step in our CI journey is to set up a GitHub repository to store our Python application's source code. If you already have a repository, feel free to skip this step. Otherwise, let's create a new repository on GitHub by following these steps:

- Go to github.com and sign in to your account.
- Click on the "+" button in the top-right corner and select "New repository."
- Give your repository a name and an optional description.
- Choose the appropriate visibility option based on your needs.
- Initialize the repository with a README file.
- Click on the "Create repository" button to create your new GitHub repository.

Great! Now that we have our repository set up, we can move on to the next step.

## Create an AWS CodePipeline
In this step, we'll create an AWS CodePipeline to automate the continuous integration process for our Python application. AWS CodePipeline will orchestrate the flow of changes from our GitHub repository to the deployment of our application. Let's go ahead and set it up:

- Go to the AWS Management Console and navigate to the AWS CodePipeline service.
- Click on the "Create pipeline" button.
- Provide a name for your pipeline and click on the "Next" button.
- For the source stage, select "GitHub" as the source provider.
- Connect your GitHub account to AWS CodePipeline and select your repository.
- Choose the branch you want to use for your pipeline.
- In the build stage, select "AWS CodeBuild" as the build provider.
- Create a new CodeBuild project by clicking on the "Create project" button.
- Configure the CodeBuild project with the necessary settings for your Python application, such as the build environment,  build commands, and artifacts.
- Save the CodeBuild project and go back to CodePipeline.
- Continue configuring the pipeline stages, such as deploying your application using AWS Elastic Beanstalk or any other suitable deployment option.
- Review the pipeline configuration and click on the "Create pipeline" button to create your AWS CodePipeline.

Awesome job! We now have our pipeline ready to roll. Let's move on to the next step to set up AWS CodeBuild.

## Configure AWS CodeBuild

In this step, we'll configure AWS CodeBuild to build our Python application based on the specifications we define. CodeBuild will take care of building and packaging our application for deployment. Follow these steps:

- In the AWS Management Console, navigate to the AWS CodeBuild service.
- Click on the "Create build project" button.
- Provide a name for your build project.
- For the source provider, choose "AWS CodePipeline."
- Select the pipeline you created in the previous step.
- Configure the build environment, such as the operating system, runtime, and compute resources required for your Python application.
- Specify the build commands, such as installing dependencies and running tests. Customize this based on your application's requirements.
- Set up the artifacts configuration to generate the build output required for deployment.
- Review the build project settings and click on the "Create build project" button to create your AWS CodeBuild project.

Fantastic! With AWS CodeBuild all set up, we're now ready to witness the magic of continuous integration in action.

## Trigger the CI Process

In this final step, we'll trigger the CI process by making a change to our GitHub repository. Let's see how it works:

- Go to your GitHub repository and make a change to your Python application's source code. It could be a bug fix, a new feature, or any other change you want to introduce.
- Commit and push your changes to the branch configured in your AWS CodePipeline.
- Head over to the AWS CodePipeline console and navigate to your pipeline.
- You should see the pipeline automatically kick off as soon as it detects the changes in your repository.
- Sit back and relax while AWS CodePipeline takes care of the rest. It will fetch the latest code, trigger the build process with AWS CodeBuild, and deploy the application if you configured the deployment stage.

### Configure AWS CodeDeploy (Continuous Deployment)

1. **Create IAM Roles:**
   * Create **`CodeDeploy-Service-Role`** with the `AWSCodeDeployRole` managed policy.
   * Create **`EC2-CodeDeploy-Role`** with S3 read permissions and attach it as an Instance Profile to your EC2 server.
2. **Prepare the EC2 Target (`cloud-telemetry-server`):**
   * Launch an Ubuntu EC2 instance tagged `Name=cloud-telemetry-server` and allow inbound traffic on port `5000`.
   * Install **Docker** and the **AWS CodeDeploy Agent** (`codedeploy-agent`) on the instance.
3. **Create CodeDeploy Application & Deployment Group:**
   * In AWS CodeDeploy, create an application named `cloud-telemetry-app` (Compute platform: **EC2/On-premises**).
   * Create a deployment group (`cloud-telemetry-prod-group`) targeting the EC2 tag `Name=cloud-telemetry-server`.
4. **Connect Deploy Stage to CodePipeline:**
   * Edit `cloud-telemetry-cicd-pipeline`, add a **Deploy** stage using **AWS CodeDeploy**, and select `cloud-telemetry-app` and `cloud-telemetry-prod-group`.

### Verify End-to-End CI/CD Deployment

1. Push any code update to the `main` branch on GitHub.
2. Confirm **Source**, **Build**, and **Deploy** all turn green in **AWS CodePipeline**.
3. Open `http://<EC2-PUBLIC-IP>:5000` in your browser and verify the live dashboard, `/health`, and `/api/info` endpoints.
