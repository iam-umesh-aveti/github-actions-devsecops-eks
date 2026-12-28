# Setup guide

Region: `ap-south-1`. Replace every `<...>` value with your own.
Required tools: Git, AWS CLI v2, eksctl, kubectl.

## 1. GitHub repository

1. Create a **private** repo named `github-actions-devsecops-eks` with no README. 2. Add an SSH key:
   ```bash
   ssh-keygen -t ed25519 -C "<EMAIL>" -f ~/.ssh/umesh_mega_project
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/umesh_mega_project
   cat ~/.ssh/umesh_mega_project.pub   # GitHub > Settings > SSH keys
   ```
3. Push only the first CI workflow and the app code to `main`:
   ```bash
   git init && git add . && git status
   git commit -m "ci: initial commit"
   git branch -M main
   git remote add origin git@github.com:<GITHUB_USER>/github-actions-devsecops-eks.git
   git push -u origin main
   git checkout -b feature/initial-ci
   ```
4. **Ruleset `protect-main`** (Settings > Rules > Rulesets), target `main`:
   - Restrict deletions and block force pushes
   - Require a PR with 1 approval
   - Dismiss stale approvals and require approval of the latest push
   - Require conversation resolution
   - Allow squash merge

   On GitHub Free, rulesets are enforced only on public repos.
5. **Environments** (Settings > Environments):
   - `dev`: allow `feature/*`, `bugfix/*`, `hotfix/*`, `main`
   - `prod`: allow `main`, `refs/pull/*/merge`

## 2. EKS cluster and network

```bash
eksctl create cluster -f infrastructure/eks-config.yaml
aws eks update-kubeconfig --name umesh-mega-demo-eks --region ap-south-1
kubectl get nodes   # expect 2 nodes, Ready
```

`eksctl` creates the VPC, the **cluster IAM role** and the **node IAM role** for you, so you don't create those by hand.

Then add the DevOps and database subnets:

```bash
chmod u+x infrastructure/setup-network.sh
./infrastructure/setup-network.sh
```

Create these security groups in the EKS VPC:

| Group | Inbound rule |
|---|---|
| `sonar_sg` | 22 from your IP, 9000 from anywhere (lab only) |
| `rds-sg` | 5432 from `sonar_sg` and from `eks-cluster-sg-umesh-mega-demo-eks-...` |

## 3. RDS PostgreSQL

1. **RDS > Subnet groups > Create:** name `rds-subnet-group`, select the EKS VPC and the two private database subnets.
2. **RDS > Databases > Create database:**

   | Setting | Value |
   |---|---|
   | Engine | PostgreSQL 15 |
   | Identifier | `rds-database` |
   | Master user | `postgres` |
   | Subnet group | `rds-subnet-group` |
   | Security group | `rds-sg` |
   | Public access | No |

3. Wait for **Available** and copy the endpoint.
4. From the SonarQube EC2 instance, connect:
   ```bash
   sudo apt update && sudo apt install -y postgresql-client
   psql -h <RDS_ENDPOINT> -U postgres -d postgres
   ```
5. Create the DEV and PROD databases:
   ```sql
   CREATE ROLE dev_app_user LOGIN;
   \password dev_app_user
   GRANT dev_app_user TO postgres;
   CREATE DATABASE dev_database OWNER dev_app_user;

   CREATE ROLE prod_app_user LOGIN;
   \password prod_app_user
   GRANT prod_app_user TO postgres;
   CREATE DATABASE prod_database OWNER prod_app_user;

   \connect dev_database
   GRANT USAGE, CREATE ON SCHEMA public TO dev_app_user;
   \connect prod_database
   GRANT USAGE, CREATE ON SCHEMA public TO prod_app_user;
   \l
   ```

## 4. SonarQube in Docker (EC2: Ubuntu, c7i-flex.large, public subnet)

1. Install Docker and the PostgreSQL client:
   ```bash
   sudo apt update
   sudo apt install -y docker.io postgresql-client
   ```
2. Set the kernel limits on the EC2 host:
   ```bash
   printf 'vm.max_map_count=524288\nfs.file-max=131072\n' | sudo tee /etc/sysctl.d/99-sonarqube.conf
   sudo sysctl --system
   ```
3. Create the database (`psql -h <RDS_ENDPOINT> -U postgres -d postgres`):
   ```sql
   CREATE USER sonar WITH PASSWORD '<SONAR_DB_PASSWORD>';
   GRANT sonar TO postgres;
   CREATE DATABASE sonarqube OWNER sonar;
   \q
   ```
4. Start the container:
   ```bash
   sudo docker run -d --name sonarqube --restart unless-stopped \
     -p 9000:9000 --ulimit nofile=131072:131072 --ulimit nproc=8192:8192 \
     -v sonarqube_data:/opt/sonarqube/data \
     -v sonarqube_logs:/opt/sonarqube/logs \
     -v sonarqube_extensions:/opt/sonarqube/extensions \
     sonarqube:lts-community
   ```
5. Copy the properties file out of the container:
   ```bash
   sudo docker cp sonarqube:/opt/sonarqube/conf/sonar.properties .
   ```
6. Edit it (`sudo nano sonar.properties`) and add:
   ```properties
   sonar.jdbc.username=sonar
   sonar.jdbc.password=<SONAR_DB_PASSWORD>
   sonar.jdbc.url=jdbc:postgresql://<RDS_ENDPOINT>:5432/sonarqube
   ```
7. Copy it back and restart:
   ```bash
   sudo docker cp sonar.properties sonarqube:/opt/sonarqube/conf/sonar.properties
   sudo docker restart sonarqube
   sudo docker logs -f sonarqube   # wait for "SonarQube is operational"
   ```
8. Open `http://<EC2_IP>:9000`, log in with `admin` / `admin` and change the password.
9. Create the backend and frontend projects, quality gates (backend above 60%, frontend above 40%) and an analysis token.

> Changes made inside the container are lost if the container is removed. Repeat steps 5 to 7 after recreating it.

## 5. ECR repositories

Create private repositories `backend` and `frontend` with **immutable tags**.

## 6. IAM policies and roles

**Step 1. OIDC provider:** IAM > Identity providers > Add provider > OpenID Connect.
URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`.

**Step 2. Policies:** IAM > Policies > Create policy > JSON.

`ECR-push-policy`
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": [
        "arn:aws:ecr:ap-south-1:<ACCOUNT_ID>:repository/backend",
        "arn:aws:ecr:ap-south-1:<ACCOUNT_ID>:repository/frontend"
      ]
    }
  ]
}
```

`EKS-Deploy-Policy`
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "eks:DescribeCluster",
      "Resource": "arn:aws:eks:ap-south-1:<ACCOUNT_ID>:cluster/umesh-mega-demo-eks"
    },
    {
      "Effect": "Allow",
      "Action": "ecr:DescribeImages",
      "Resource": [
        "arn:aws:ecr:ap-south-1:<ACCOUNT_ID>:repository/backend",
        "arn:aws:ecr:ap-south-1:<ACCOUNT_ID>:repository/frontend"
      ]
    }
  ]
}
```

**Step 3. Roles:** IAM > Roles > Create role > **Custom trust policy**, paste the JSON, then attach the policy.

`ECR-push-role` (attach `ECR-push-policy`)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": [
            "repo:iam-umesh-aveti@<OWNER_ID>/github-actions-devsecops-eks@<REPO_ID>:ref:refs/heads/feature/*",
            "repo:iam-umesh-aveti@<OWNER_ID>/github-actions-devsecops-eks@<REPO_ID>:ref:refs/heads/bugfix/*",
            "repo:iam-umesh-aveti@<OWNER_ID>/github-actions-devsecops-eks@<REPO_ID>:ref:refs/heads/hotfix/*"
          ]
        }
      }
    }
  ]
}
```

`EKS-Deploy_DevRole` (attach `EKS-Deploy-Policy`)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:iam-umesh-aveti@<OWNER_ID>/github-actions-devsecops-eks@<REPO_ID>:environment:dev"
        }
      }
    }
  ]
}
```

`EKS-Deploy-ProdRole` (attach `EKS-Deploy-Policy`)

Use the same trust policy as the DEV role, but end `sub` with `environment:prod`.

Copy your exact `sub` prefix from repo Settings > Actions > OIDC.

## 7. EKS access for the deploy roles

1. EKS > `umesh-mega-demo-eks` > **Access** > Create access entry (type Standard):

   | IAM role | Kubernetes group |
   |---|---|
   | `EKS-Deploy_DevRole` | `Deployer_dev` |
   | `EKS-Deploy-ProdRole` | `Deployer_prod` |

2. Create the namespaces and permissions:
   ```bash
   kubectl create namespace dev
   kubectl create namespace prod
   kubectl apply -f kubernetes/deployer-rbac.yaml
   ```
3. Add the database passwords to the secret files, apply them, then remove the passwords again:
   ```bash
   kubectl apply -f dev_backend_db_secret.yaml
   kubectl apply -f prod_backend_db_secret.yaml
   ```
4. Check access (expect `yes`):
   ```bash
   kubectl auth can-i create deployments -n dev --as=test --as-group=Deployer_dev
   kubectl auth can-i create deployments -n prod --as=test --as-group=Deployer_prod
   ```

## 8. GitHub variables and secrets

| Where | Name | Value |
|---|---|---|
| Repo secret | `SONAR_TOKEN` | SonarQube analysis token |
| Repo secret | `GH_PAT` | GitHub personal access token used by the workflows |
| Repo variable | `SONAR_HOST_URL` | `http://<EC2_IP>:9000` |
| Repo variable | `AWS_REGION` | `ap-south-1` |
| Repo variable | `AWS_ACCOUNT_ID` | `<ACCOUNT_ID>` |
| Repo variable | `AWS_ARN_ROLE` | `ECR-push-role` ARN |
| Repo variable | `EKS_CLUSTER_NAME` | `umesh-mega-demo-eks` |
| `dev` environment | `DB_NAME` | `dev_database` |
| `dev` environment | `EKS_DEPLOY_ARN_DEV_ROLE` | DEV role ARN |
| `prod` environment | `DB_NAME` | `prod_database` |
| `prod` environment | `EKS_DEPLOY_ARN_PROD_ROLE` | PROD role ARN |

## 9. Pipelines

| Workflow | Runs when | Does |
|---|---|---|
| CI | Push to feature, bugfix or hotfix | Trivy → build and test → SonarQube → image build → Trivy → push to ECR |
| DEV deploy | CI succeeds | Deploy by image digest → rollout check → smoke test |
| Create PR | Called after DEV succeeds | Verify commit → open or update PR |
| PROD deploy | Automated PR merged | Approval → deploy same images → smoke test |

If the image scan fails on the backend, add this to `pom.xml` under `<properties>` (check for newer versions):

```xml
<jackson-bom.version>3.2.3</jackson-bom.version>
<tomcat.version>11.0.25</tomcat.version>
```

## 10. First release

1. Check the files and Git history for secrets, then make the repo public.
2. Invite a second account (`<REVIEWER>`) with Write access.
3. Enable Settings > Actions > General > **Allow GitHub Actions to create and approve pull requests**.
4. In `prod`, add yourself as required reviewer, enable **Prevent self-review**, and disable admin bypass.
5. Push all workflows to `feature/initial-ci` and wait for CI.
6. In `protect-main`, require the CI status checks.
7. One time only: disable `protect-main`, run `git push origin HEAD:main`, then **enable it again**.
8. Make a small change under `frontend/` or `backend/`, then commit and push to the feature branch.
9. `<REVIEWER>` approves and squash merges the PR.
10. You approve the PROD deployment in Actions.

## Open the application

Allow TCP 30080 (DEV) and 30081 (PROD) from your IP on the EKS node security group, then get a node's public IP:

```bash
kubectl get nodes -o wide
```

- DEV: `http://<NODE_PUBLIC_IP>:30080`
- PROD: `http://<NODE_PUBLIC_IP>:30081`

## 11. Troubleshooting

| Problem | Check |
|---|---|
| CI did not start | Branch name and `paths` filter |
| AWS login fails | Role trust policy `sub` and `id-token: write` |
| ECR push fails | Tag already exists (tags are immutable), or missing permission |
| DEV deploy blocked | `main` allowed in the `dev` environment |
| Images not found | CI must run from a push, not a manual run |
| Pod stuck in Init | RDS security group and endpoint |
| SonarQube not starting | `sudo docker logs --tail 100 sonarqube` |

## 12. Cleanup (to stop AWS charges)

Delete the app resources, SonarQube EC2, RDS instance and subnet group, ECR repos, the extra subnets, route table and security groups, then:

```bash
eksctl delete cluster -f infrastructure/eks-config.yaml
```
