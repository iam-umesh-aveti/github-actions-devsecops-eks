# Setup guide

Region: `ap-south-1`. Replace every `<...>` value with your own.
Required tools: Git, AWS CLI v2, eksctl, kubectl.

## 1. GitHub repository

1. Create a **private** repo named `github-actions-devsecops-eks` with no README. 
2. Add an SSH key:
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

## 2. AWS infrastructure

### EKS

Use `infrastructure/eks-config.yaml` for cluster `umesh-mega-demo-eks`, zones `ap-south-1a` and `ap-south-1b`, `withOIDC: true`, and 2 × `c7i-flex.large` nodes.

```bash
eksctl create cluster -f infrastructure/eks-config.yaml
```

### Network

This creates 2 public DevOps subnets and 2 private database subnets.

```bash
cd infrastructure
chmod u+x setup-network.sh
./setup-network.sh
```

### Security groups

| Group | Inbound rule |
|---|---|
| `umesh-sonarqube-sg` | 22 from your IP, 9000 from anywhere (lab only) |
| `umesh-rds-sg` | 5432 from the SonarQube group and the EKS node group |

### RDS

- Subnet group: `umesh-subnet-group` (the 2 private subnets)
- PostgreSQL, identifier `umesh-mega-postgres`, master user `postgres`
- Security group `umesh-rds-sg`

## 3. SonarQube in Docker (EC2: Ubuntu, c7i-flex.large, public subnet)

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
6. Edit it (`sudo vim sonar.properties`) and add:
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
9. Create projects `backend` and `frontend`, quality gates (backend above 60%, frontend above 40%) and an analysis token.

> Changes made inside the container are lost if the container is removed. Repeat steps 5 to 7 after recreating it.

## 4. ECR and IAM

1. Create private ECR repos `umesh-mega-backend` and `umesh-mega-frontend` with **immutable tags**.
2. Add an IAM OIDC provider: URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`.
3. Create these roles:

| Role | Permissions | Trusted `sub` ending |
|---|---|---|
| `UmeshGitHubActionsECRPushRole` | ECR login and push to both repos | `ref:refs/heads/feature/*` (also `bugfix/*`, `hotfix/*`) |
| `UmeshGitHubActionsEKSDeployDevRole` | `eks:DescribeCluster`, `ecr:DescribeImages` | `environment:dev` |
| `UmeshGitHubActionsEKSDeployProdRole` | `eks:DescribeCluster`, `ecr:DescribeImages` | `environment:prod` |

Trust policy (use `StringLike` when the value has `*`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:<GITHUB_USER>@<OWNER_ID>/github-actions-devsecops-eks@<REPO_ID>:environment:dev"
      }
    }
  }]
}
```

If you renamed an existing repo, update the `sub` in all three roles (and in your `infrastructure/*Role.json` files) to `github-actions-devsecops-eks`, then run `git remote set-url origin git@github.com:<GITHUB_USER>/github-actions-devsecops-eks.git`.

Copy your exact `sub` prefix from repo Settings > Actions > OIDC.

ECR push actions: `GetAuthorizationToken` (resource `*`), `BatchCheckLayerAvailability`, `BatchGetImage`, `InitiateLayerUpload`, `UploadLayerPart`, `CompleteLayerUpload`, `PutImage`.

## 5. Cluster access, databases and secrets

1. In EKS > Access, create a Standard access entry for each deploy role:
   - DEV role → group `umesh-github-actions-deployer-dev`
   - PROD role → group `umesh-github-actions-deployer-prod`
2. Create namespaces and RBAC:
   ```bash
   kubectl create namespace dev
   kubectl create namespace prod
   kubectl apply -f kubernetes/deployer-rbac.yaml
   ```
3. Create the databases in `psql` (DEV shown, repeat with `prod`):
   ```sql
   CREATE ROLE dev_app_user LOGIN;
   \password dev_app_user
   GRANT dev_app_user TO postgres;
   CREATE DATABASE dev_database OWNER umesh_dev_app_user;
   REVOKE dev_app_user FROM postgres;
   \connect dev_database
   GRANT USAGE, CREATE ON SCHEMA public TO dev_app_user;
   ```
4. Put the passwords in the two secret YAML files, apply them, then restore the placeholders. **Never commit real passwords.**
   ```bash
   kubectl apply -f dev_backend_db_secret.yaml
   kubectl apply -f prod_backend_db_secret.yaml
   ```

## 6. GitHub variables and secrets

| Where | Name | Value |
|---|---|---|
| Repo secret | `SONAR_TOKEN` | analysis token |
| Repo variable | `SONAR_HOST_URL` | `http://<EC2_IP>:9000` |
| Repo variable | `AWS_REGION` | `ap-south-1` |
| Repo variable | `AWS_ACCOUNT_ID` | `<ACCOUNT_ID>` |
| Repo variable | `AWS_ROLE_ARN` | ECR push role ARN |
| Repo variable | `EKS_CLUSTER_NAME` | `umesh-mega-demo-eks` |
| `dev` environment | `DB_NAME` | `dev_database` |
| `dev` environment | `AWS_EKS_DEPLOY_ROLE_ARN` | DEV role ARN |
| `prod` environment | `DB_NAME` | `prod_database` |
| `prod` environment | `AWS_EKS_DEPLOY_ROLE_ARN` | PROD role ARN |

In PROD deploy, set `role-to-assume: ${{ vars.AWS_EKS_DEPLOY_ROLE_ARN }}`. Remove the `_PROD` suffix if it is there.

## 7. Pipelines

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

## 8. First release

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

## 9. Troubleshooting

| Problem | Check |
|---|---|
| CI did not start | Branch name and `paths` filter |
| AWS login fails | Role trust policy `sub` and `id-token: write` |
| ECR push fails | Tag already exists (tags are immutable), or missing permission |
| DEV deploy blocked | `main` allowed in the `dev` environment |
| Images not found | CI must run from a push, not a manual run |
| Pod stuck in Init | RDS security group and endpoint |
| SonarQube not starting | `sudo docker logs --tail 100 sonarqube` |

## 10. Cleanup (to stop AWS charges)

Delete the app resources, SonarQube EC2, RDS instance and subnet group, ECR repos, the extra subnets, route table and security groups, then:

```bash
eksctl delete cluster -f infrastructure/eks-config.yaml
```
