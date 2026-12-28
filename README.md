# github-actions-devsecops-eks

This project automatically tests, scans and deploys a user management app to AWS whenever new code is pushed.

## What the app does

You can add, view, edit and delete users.

| Part | Built with |
|---|---|
| Frontend (screen) | React, served by Nginx |
| Backend (logic) | Java 21, Spring Boot |
| Database (storage) | PostgreSQL on Amazon RDS |

## How a change reaches production

```mermaid
flowchart TD
    A[Push code to a feature branch] --> B[Scan, build and test]
    B --> C[Create container images and scan them]
    C --> D[Store images in Amazon ECR]
    D --> E[Deploy to DEV]
    E --> F[Pull request is created automatically]
    F --> G[A person reviews and merges]
    G --> H[A person approves production]
    H --> I[Deploy the same images to PROD]
```

If a test or security check fails, the change stops there.

## Tools used

| Purpose | Tool |
|---|---|
| Automation | GitHub Actions |
| Code quality | SonarQube |
| Security scanning | Trivy |
| Containers | Docker, Amazon ECR |
| Running the app | Kubernetes on Amazon EKS |
| AWS login without stored keys | OIDC and IAM roles |

## Folders

| Folder or file | What is inside |
|---|---|
| `.github/workflows/` | The automation pipelines |
| `backend/` | Java application |
| `frontend/` | React application |
| `infrastructure/` | EKS config, network script, IAM policies |
| `kubernetes/` | Deployment files for DEV and PROD |
| `*_backend_db_secret.yaml` | Database secret templates (no real passwords) |

## Run it yourself

Follow the [setup guide](SETUP.md).

## Screenshots

See the [project screenshots](SCREENSHOTS.md).
