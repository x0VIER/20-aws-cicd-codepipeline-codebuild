# Lab 20: Automated CI/CD Pipeline with AWS CodePipeline & CodeBuild

## Overview

This lab focuses on building an automated Continuous Integration/Continuous Delivery (CI/CD) pipeline using AWS CodePipeline and AWS CodeBuild. Participants will learn to integrate source control, build code, run tests, and deploy a simple application, demonstrating essential DevOps skills for accelerating software delivery and ensuring quality.

## Technologies Used

*   AWS CodePipeline
*   AWS CodeBuild
*   AWS CodeCommit (or GitHub/S3 for source)
*   AWS S3 (for deployment target)
*   AWS IAM (Identity and Access Management)
*   A simple web application (e.g., static HTML, Python Flask)
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Understand the principles of CI/CD and its benefits.
*   Configure AWS CodeCommit as a source repository (or integrate with GitHub).
*   Define build specifications using `buildspec.yaml` for AWS CodeBuild.
*   Create and configure an AWS CodeBuild project to build and test code.
*   Construct an end-to-end CI/CD pipeline using AWS CodePipeline.
*   Deploy a simple application to an S3 bucket (or EC2 instance).
*   Manage IAM roles and permissions for CodePipeline and CodeBuild.

## Lab Structure

```
.gitignore
README.md
app/
├── index.html
├── style.css
└── script.js
buildspec.yaml
```

## Setup Instructions

1.  **AWS Account:** Ensure you have an active AWS account with appropriate permissions to create CodePipeline, CodeBuild, CodeCommit, S3, and IAM resources.
2.  **AWS CLI (Optional):** Install and configure the AWS Command Line Interface for programmatic interaction, though the AWS Management Console can be used for all steps.
3.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/20-aws-cicd-codepipeline-codebuild.git
    cd 20-aws-cicd-codepipeline-codebuild
    ```
4.  **Prepare Web Application:** Place your simple static web application files (e.g., `index.html`, `style.css`, `script.js`) into the `app/` directory.

## Lab Tasks

### Task 1: Prepare Source Repository

*   **Option A (AWS CodeCommit):** Create a new CodeCommit repository. Push the contents of this lab (`app/` directory and `buildspec.yaml`) to it.
*   **Option B (GitHub):** Create a new GitHub repository for this lab. Push the contents of this lab to it. Ensure you have a GitHub connection configured in AWS CodePipeline.
*   **Option C (S3):** Upload a zip file of your `app/` content to an S3 bucket.

### Task 2: Define Build Specification (`buildspec.yaml`)

*   Create a `buildspec.yaml` file in the root of your repository. This file will instruct CodeBuild on how to build and package your application.
*   For a static website, the `buildspec.yaml` might simply copy files to an artifact directory.
    ```yaml
    version: 0.2

    phases:
      install:
        commands:
          - echo Nothing to install...
      build:
        commands:
          - echo Build started on `date`
          - echo Copying files...
          - cp -R app/* .
    artifacts:
      files:
        - 
          - index.html
          - style.css
          - script.js
    ```

### Task 3: Create AWS CodeBuild Project

*   Create an IAM role for CodeBuild with permissions to access your source, S3 artifact bucket, and CloudWatch Logs.
*   Create a new CodeBuild project:
    *   Select your source provider (CodeCommit, GitHub, S3).
    *   Choose a managed image (e.g., Ubuntu standard).
    *   Specify the `buildspec.yaml` file.
    *   Configure an S3 bucket for build artifacts.

### Task 4: Create AWS CodePipeline

*   Create an IAM role for CodePipeline with permissions to access CodeCommit/GitHub, CodeBuild, and S3.
*   Create a new CodePipeline:
    *   **Source Stage:** Configure it to pull code from your chosen source repository (CodeCommit, GitHub, or S3).
    *   **Build Stage:** Add a build action and select your CodeBuild project.
    *   **Deploy Stage:** Add a deploy action to deploy the build artifacts to a new S3 bucket configured for static website hosting.
*   Start the pipeline and observe its execution.

### Task 5: Verify Deployment

*   Once the pipeline successfully completes, navigate to the S3 bucket where your application was deployed.
*   Access the static website endpoint of the S3 bucket to verify that your application is live and accessible.
*   Make a small change to `index.html` in your source repository, commit, and push it. Observe the pipeline automatically re-run and deploy the updated content.

## Expected Outcome

By the end of this lab, you will have a fully automated CI/CD pipeline that builds and deploys a simple web application. Your `README.md` should include details of your pipeline configuration, `buildspec.yaml`, and screenshots/output demonstrating successful pipeline runs and application deployment. The URL of your deployed application should also be included.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

