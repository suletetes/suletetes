# Suleiman Abdulkadir

**Software Engineer | DevOps & Cloud Engineering**

I build software applications, automate cloud infrastructure and develop reliable delivery pipelines. My work spans software engineering, AWS cloud architecture, infrastructure as code, CI/CD automation and application security.

[Portfolio](https://suleops.dev) · [LinkedIn](https://linkedin.com/in/suletete) · [Email](mailto:suleiman.abdulkadir.dev@gmail.com)

## Engineering focus

- **Cloud infrastructure:** AWS environments defined as code with Terraform, AWS CDK and SAM, from networking and IAM to the services that run on top.
- **DevOps and platform engineering:** GitOps delivery with ArgoCD, GitHub Actions pipelines using OIDC credentials, and policy-as-code checks in CI.
- **Software engineering:** TypeScript and Python services, from Express and FastAPI APIs to React front ends.
- **Security and reliability:** least-privilege IAM, KMS encryption, secret scanning and automated rollback paths.

## Selected engineering projects

- **[DriftGuard](https://github.com/suletetes/DriftGuard)** (validated prototype)  
  Terraform provisions the AWS networking, IAM and EKS infrastructure, while Argo CD continuously reconciles Kubernetes workloads from Git. Gatekeeper enforces admission policies, with observability tooling providing operational visibility. CI runs Terraform checks, policy conformance tests and secret scanning. Architecture notes in [docs/architecture](https://github.com/suletetes/DriftGuard/tree/main/docs/architecture).

- **[VaultStream](https://github.com/suletetes/vaultstream)** (development prototype)  
  Encrypted file vault on AWS. Per-file KMS envelope encryption, DynamoDB single-table metadata, Redis cache-aside reads and S3 lifecycle tiering, provisioned with AWS CDK. The development environment deploys through GitHub Actions using OIDC, with signed-URL sharing and an audit log. Diagrams in [docs](https://github.com/suletetes/vaultstream/tree/main/docs).

- **[EventForge](https://github.com/suletetes/EventForge)** (validated prototype)  
  Order processing platform that runs ECS Fargate and Lambda in one system: the Express API stays on containers for consistent latency while bursty work runs serverless. Step Functions coordinates a saga with compensation, EventBridge fans out to SQS queues with dead-letter alarms, and X-Ray traces requests.

- **[ShipGuard](https://github.com/suletetes/ShipGuard)** (validated prototype)  
  Deployment platform with security gates. AWS CodePipeline builds and scans the artifact, deploys to staging for approval, then shifts canary traffic with CodeDeploy blue/green. CloudWatch alarms trigger automatic rollback on 5xx errors.

- **[TechVerse](https://github.com/suletetes/TechVerse)** (experimental)  
  Full-stack e-commerce application built with the MERN stack: React storefront, Express API, MongoDB data model and an admin dashboard. Covers authentication, product search, cart, wishlist and order tracking, with CI workflows configured for tests and deployment.

## Engineering principles and practices

Standards I hold across the projects above:

- **Reproducible infrastructure:** every environment is version controlled and provisionable from code.
- **Automated validation:** tests and deployment checks gate changes in CI.
- **Least privilege:** scoped IAM roles and short-lived credentials.
- **Observability and recovery:** metrics, traces and rollback paths defined before deployment.
- **Documentation:** architecture and decisions live next to the code.

## Core Technical Stack

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS CDK](https://img.shields.io/badge/AWS_CDK-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS SAM](https://img.shields.io/badge/AWS_SAM-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

**Languages & Backend**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Data & Application**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

## Contact

Open to opportunities across Software Engineering, DevOps and Cloud Engineering, including remote roles. Also interested in freelance engagements and engineering collaborations.
