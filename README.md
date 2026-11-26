# Solar System App: Automated CI/CD Pipeline

The application code and the automation that tests, packages and deploys it.

A simple **HTML + MongoDB + Node.js** project that displays the Solar System and its planets, wrapped in a CI/CD pipeline that ships it to Kubernetes.

This is **repo 2 of 2**. The AWS platform it runs on is built by the sister repo:
[`solar-system-application-aws-infrastructure`](https://github.com/HTI-Graduation-Project/solar-system-application-aws-infrastructure).

> The cluster from the infrastructure repo must exist before the deploy step can work.

---

## What this repo does

1. Holds the Node.js application (server, controller, tests, front end).
2. Packages it into a Docker image.
3. Runs a GitHub Actions pipeline on changes.
4. Deploys it to the EKS cluster using Kubernetes manifests.
5. Includes monitoring configuration to watch the app and cluster.

```mermaid
flowchart LR
    Dev([Developer]) -->|git push| GH[GitHub]
    GH --> CI{{GitHub Actions}}
    CI --> T[Install + unit tests + coverage]
    T --> B[Docker build]
    B --> REG[(Image registry)]
    REG --> CD[Deploy with kubernetes/ manifests]
    CD --> EKS[[EKS cluster from infra repo]]
    EKS --> APP[Solar System app] --- DB[(MongoDB)]
    MON[monitoring/] -.metrics.-> EKS
```

---

## Repository structure

```
Automated-CI-CD-pipeline-for-solar-system-application/
├── .github/workflows/   # CI/CD pipeline definitions (GitHub Actions)
├── kubernetes/          # Kubernetes manifests used to deploy the app
├── monitoring/          # Monitoring setup for the app and cluster
├── images/              # Pictures used by the app and docs
├── app.js               # Server entry point
├── app-controller.js    # Application logic
├── app-test.js          # Unit tests
├── index.html           # Front end page
├── Dockerfile           # How to build the container image
├── .dockerignore        # Files kept out of the image
├── package.json         # Dependencies and npm scripts
├── package-lock.json
├── SECURITY.md          # Security policy
├── terraform.tfstate    # See the warning below
└── README.md
```

> **Warning:** `terraform.tfstate` should not be in this repo. State files can contain secrets. Remove it with `git rm --cached terraform.tfstate`, add `*.tfstate*` to `.gitignore`, and rotate anything sensitive that was inside. Terraform state lives in S3, managed by the infrastructure repo.

---

## Prerequisites

| Tool | Why |
|---|---|
| Node.js and npm | Run and test the app locally |
| Docker | Build and run the container |
| MongoDB (local, Docker, or hosted) | The app reads planet data from it |
| kubectl + AWS CLI | Deploy to the EKS cluster |
| A running EKS cluster | Built by the infrastructure repo |

Check your tools:

```bash
node --version && npm --version
docker --version
kubectl version --client
```

---

## How to start

### Option 1: Run locally

```bash
git clone https://github.com/HTI-Graduation-Project/Automated-CI-CD-pipeline-for-solar-system-application.git
cd Automated-CI-CD-pipeline-for-solar-system-application

npm install          # install dependencies
npm test             # run unit tests
npm run coverage     # run code coverage
npm start            # start the app
```

Open: <http://localhost:3000/>

The app needs a MongoDB connection. For this app family the usual environment variables are `MONGO_URI`, `MONGO_USERNAME` and `MONGO_PASSWORD`. Confirm the exact names in `app.js` and set them before starting:

```bash
export MONGO_URI="mongodb://<host>:27017/<database>"
export MONGO_USERNAME="<user>"
export MONGO_PASSWORD="<password>"
npm start
```

### Option 2: Run with Docker

```bash
docker build -t solar-system-app .
docker run -p 3000:3000 \
  -e MONGO_URI="..." -e MONGO_USERNAME="..." -e MONGO_PASSWORD="..." \
  solar-system-app
```

Open: <http://localhost:3000/>

### Option 3: Deploy to Kubernetes (EKS)

First make sure the cluster exists (infrastructure repo) and `kubectl` points to it:

```bash
aws eks update-kubeconfig --region us-east-1 --name <cluster-name>
kubectl get nodes
```

Then deploy:

```bash
kubectl apply -f kubernetes/
kubectl get pods
kubectl get svc
```

Open the external address shown for the service. If pods are not ready, check logs:

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### Option 4: Let the pipeline do it

Push your change to the branch that the workflow listens to (see `.github/workflows/`). GitHub Actions will run the stages for you.

---

## The CI/CD pipeline

Open the files in `.github/workflows/` for the exact definitions. The expected flow is:

| Stage | What happens |
|---|---|
| Checkout | Pull the code |
| Install | `npm install` |
| Test | `npm test` and `npm run coverage` |
| Build | Build the Docker image from the `Dockerfile` |
| Push | Send the image to a registry |
| Deploy | Apply the manifests in `kubernetes/` to the EKS cluster |

Fill this table from your workflow files:

| Item | Value |
|---|---|
| Workflow file names | _fill in_ |
| Trigger branches | _fill in_ |
| Image registry | _fill in_ |
| Required GitHub secrets | _usually AWS credentials, registry login, and Mongo credentials_ |

---

## Monitoring

The `monitoring/` folder holds the setup used to watch the app and the cluster (metrics, dashboards, alerts). Describe here which tools you used and how to open the dashboard, for example the URL or the `kubectl port-forward` command.

---

## How this repo connects to the infrastructure repo

| Topic | Infrastructure repo | This repo |
|---|---|---|
| Cluster | Creates the EKS cluster with Terraform | Deploys the app into that cluster |
| Order | Runs first | Runs after the cluster exists |
| Credentials | Needs AWS access to create resources | Needs AWS and cluster access to deploy |
| State | Keeps Terraform state in S3 | Should not keep any state file |

Short version: **Repo 1 builds the house, Repo 2 moves the app in.**

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| App starts but shows no planet data | MongoDB not reachable or wrong credentials | Check the Mongo environment variables and network access |
| `npm test` fails on database | Tests need a Mongo connection | Set the Mongo variables first |
| Pod in `CrashLoopBackOff` | Missing env vars or bad image | `kubectl logs <pod>` |
| Pod in `ImagePullBackOff` | Wrong image name or registry login | Fix the image tag in the manifest or add a pull secret |
| `kubectl` connection refused | Wrong kubeconfig | Re-run `aws eks update-kubeconfig` |
| Pipeline cannot deploy | Missing secrets or cluster access | Check GitHub secrets and cluster permissions |

---

## Security

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

- Keep all passwords and keys in GitHub Secrets and Kubernetes Secrets, never in code.
- Do not commit `terraform.tfstate`.
- Keep dependencies updated and check them with `npm audit`.

## Run Application
    $ npm start

## Access Application on Browser
    http://localhost:3000/


    # Solar System App: AWS Infrastructure + Automated CI/CD

A graduation project that takes a small **Node.js + MongoDB "Solar System" web app** and runs it the way a real team would: the cloud is built with code, and every change to the app is tested, packaged and shipped automatically.

The project is split into **two repositories**. One builds the place where the app lives. The other builds and ships the app itself.

| # | Repository | Job | Main tech |
|---|------------|-----|-----------|
| 1 | [`solar-system-application-aws-infrastructure`](https://github.com/HTI-Graduation-Project/solar-system-application-aws-infrastructure) | Creates the AWS platform (Kubernetes cluster on EKS) | Terraform, AWS, S3 remote state, GitHub Actions |
| 2 | [`Automated-CI-CD-pipeline-for-solar-system-application`](https://github.com/HTI-Graduation-Project/Automated-CI-CD-pipeline-for-solar-system-application) | Holds the app code and the pipeline that tests, builds and deploys it | Node.js, MongoDB, Docker, Kubernetes, GitHub Actions, monitoring |

Each repo has its own README with the deep details:

- Infrastructure repo: see [`infrastructure/README.md`](infrastructure/README.md)
- App + CI/CD repo: see [`cicd-app/README.md`](cicd-app/README.md)

---

## 1. The big picture

Think of it like a restaurant:

- **Repo 1 (infrastructure)** builds the *kitchen*: the AWS network and the Kubernetes cluster.
- **Repo 2 (app + CI/CD)** is the *recipe and the delivery team*: the app code, plus an automatic process that cooks it (build), tastes it (test) and serves it (deploy) into the kitchen.

```mermaid
flowchart LR
    Dev([Developer]) -->|git push| R2[Repo 2: App + CI/CD]
    Dev -->|git push| R1[Repo 1: Infrastructure]

    R1 -->|GitHub Actions runs terraform apply| TF[Terraform]
    TF -->|state file| S3[(S3 bucket: solar-app-s3)]
    TF -->|creates| EKS[[AWS EKS cluster]]

    R2 -->|GitHub Actions: test, scan, build| IMG[Docker image]
    IMG -->|deploy with kubernetes/ manifests| EKS
    EKS --> APP[Solar System app + MongoDB]
    MON[Monitoring] -.watches.-> EKS
```

**The one-line connection:** Repo 1 creates the Kubernetes cluster. Repo 2 deploys the app *onto* that cluster. Repo 2 cannot deploy anything until Repo 1 has built the cluster.

---

## 2. How the two repos are connected

| Connection point | In Repo 1 (infrastructure) | In Repo 2 (app + CI/CD) |
|---|---|---|
| **The cluster** | Creates it through the `solar-app-eks-module` Terraform module | Deploys the app into it using the files in `kubernetes/` |
| **Access** | Produces the cluster you connect to with `kubectl` | The pipeline needs credentials/kubeconfig for that same cluster |
| **AWS account and region** | Backend and state live in `us-east-1` (S3) | Must target the same AWS account and cluster |
| **Order of work** | Runs first, one time (then only when infra changes) | Runs on every app change, after the cluster exists |

So the rule is simple: **infrastructure first, application second.**

> Note for the team: the exact cluster name and the secrets the pipeline uses are defined inside the module and the workflow files. Keep the cluster name in one agreed place so both repos always point at the same cluster.

---

## 3. Quick start (full flow)

You need: an AWS account, `aws` CLI, `terraform` (1.10 or newer), `kubectl`, `docker`, `node` and `npm`.

### Step A: Build the platform (Repo 1)

```bash
git clone https://github.com/HTI-Graduation-Project/solar-system-application-aws-infrastructure.git
cd solar-system-application-aws-infrastructure

aws configure                       # your AWS credentials
terraform login                     # token for app.terraform.io (private module registry)
terraform init                      # connects to the S3 backend, downloads the EKS module
terraform plan
terraform apply
```

Then connect `kubectl` to the new cluster:

```bash
aws eks update-kubeconfig --region <region> --name <cluster-name>
kubectl get nodes                   # nodes should show Ready
```

### Step B: Ship the application (Repo 2)

```bash
git clone https://github.com/HTI-Graduation-Project/Automated-CI-CD-pipeline-for-solar-system-application.git
cd Automated-CI-CD-pipeline-for-solar-system-application

# Try it locally first
npm install
npm test
npm start                           # open http://localhost:3000/
```

Deploy to the cluster either by pushing to the branch that triggers the GitHub Actions pipeline, or by hand:

```bash
kubectl apply -f kubernetes/
kubectl get pods
kubectl get svc
```

Open the service address shown by `kubectl get svc` and you should see the Solar System page.

For every option, variable and troubleshooting tip, use the per-repo READMEs linked at the top.

---

## 4. Tech stack at a glance

- **Cloud:** AWS (EKS, S3)
- **Infrastructure as Code:** Terraform with a reusable EKS module and remote state in S3
- **App:** Node.js, Express-style server, MongoDB, plain HTML front end
- **Containers:** Docker
- **Orchestration:** Kubernetes
- **Automation:** GitHub Actions (in both repos)
- **Observability:** monitoring configuration in the app repo

---

## 5. Things to know before you present or share this

1. **`terraform.tfstate` is committed in the app repo.** State files can contain sensitive values. Remove it from git, add it to `.gitignore`, and rotate any secret that was inside it. Terraform state belongs in the S3 backend (which Repo 1 already uses).
2. **Never hardcode database passwords.** Pass Mongo credentials with GitHub Actions secrets and Kubernetes Secrets.
3. **Terraform `use_lockfile`** (native S3 locking) needs Terraform 1.10 or newer.

---



