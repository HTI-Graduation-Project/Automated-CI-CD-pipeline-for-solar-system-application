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

