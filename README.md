# Suleiman Abdulkadir

**Software & DevOps Engineer**

I build software applications, automate cloud infrastructure and engineer reliable delivery pipelines. My work spans software engineering, AWS cloud architecture, infrastructure as code, CI/CD automation and application security.

[Portfolio](https://suleops.dev) · [LinkedIn](https://linkedin.com/in/suletete) · [Email](mailto:suleiman.abdulkadir.dev@gmail.com)

## Engineering focus

- **Cloud infrastructure:** AWS environments defined as code with Terraform, AWS CDK and SAM, from networking and IAM to the services that run on top.
- **DevOps and platform engineering:** GitOps delivery with ArgoCD, GitHub Actions pipelines using OIDC credentials, and policy-as-code checks in CI.
- **Software engineering:** TypeScript and Python services, from Express and FastAPI APIs to React front ends.
- **Security and reliability:** least-privilege IAM, KMS encryption, secret scanning and automated rollback paths.

## Selected engineering projects

- **[DriftGuard](https://github.com/suletetes/DriftGuard)** (validated prototype)  
  GitOps platform that reconciles an AWS EKS cluster against Git. Terraform provisions networking, IAM and the cluster; ArgoCD owns day-2 state with Gatekeeper policies and observability. CI runs Terraform checks, policy conformance tests and secret scanning. Architecture notes in [docs/architecture](https://github.com/suletetes/DriftGuard/tree/main/docs/architecture).

- **[VaultStream](https://github.com/suletetes/vaultstream)** (development prototype)  
  Encrypted file vault on AWS. Per-file KMS envelope encryption, DynamoDB single-table metadata, Redis cache-aside reads and S3 lifecycle tiering, provisioned with AWS CDK. The development environment deploys through GitHub Actions using OIDC, with signed-URL sharing and an audit log. Diagrams in [docs](https://github.com/suletetes/vaultstream/tree/main/docs).

- **[EventForge](https://github.com/suletetes/EventForge)** (validated prototype)  
  Order processing platform that runs ECS Fargate and Lambda in one system: the Express API stays on containers for consistent latency while bursty work runs serverless. Step Functions coordinates a saga with compensation, EventBridge fans out to SQS queues with dead-letter alarms, and X-Ray traces requests.

- **[ShipGuard](https://github.com/suletetes/ShipGuard)** (validated prototype)  
  Deployment platform with security gates. AWS CodePipeline builds and scans the artifact, deploys to staging for approval, then shifts canary traffic with CodeDeploy blue/green. CloudWatch alarms trigger automatic rollback on 5xx errors.

- **[TechVerse](https://github.com/suletetes/TechVerse)** (experimental)  
  Full-stack e-commerce application built with the MERN stack: React storefront, Express API, MongoDB data model and an admin dashboard. Covers authentication, product search, cart, wishlist and order tracking, with CI workflows configured for tests and deployment.

## Engineering practices

Standards I hold across the projects above:

- **Reproducible infrastructure:** every environment is version controlled and provisionable from code.
- **Automated validation:** tests and deployment checks gate changes in CI.
- **Least privilege:** scoped IAM roles and short-lived credentials.
- **Observability and recovery:** metrics, traces and rollback paths defined before deployment.
- **Documentation:** architecture and decisions live next to the code.

## Core technical stack

- **Cloud and infrastructure:** AWS, Terraform, AWS CDK, AWS SAM, Kubernetes, ArgoCD, Docker, GitHub Actions, AWS CodePipeline, AWS CodeDeploy
- **Languages and backend:** TypeScript, Python, Node.js, Express, FastAPI
- **Data and application:** PostgreSQL, DynamoDB, Redis, MongoDB, React

## Contact

Open to Software Engineering, DevOps, Cloud Engineering and Platform Engineering opportunities, including remote roles. I am also available for freelance and consulting work. For professional inquiries, contact me through [LinkedIn](https://linkedin.com/in/suletete) or [email](mailto:suleiman.abdulkadir.dev@gmail.com).
