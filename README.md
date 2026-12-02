# Student Registration System: CI/CD on Amazon EKS with Jenkins, Docker and Argo CD

A three-tier application (Nginx UI, Spring Boot REST API, MySQL) that runs locally with Docker Compose and is deployed to Amazon EKS through a GitOps pipeline. Jenkins builds, tests, scans and pushes both images; Argo CD deploys whatever is committed to the kubernetes folder.

## Architecture

```
Developer
   |  git push
   v
GitHub (this repo)
   |
   v
Jenkins pipeline
   Maven build + tests (API) -> SonarQube -> Docker build (API + UI) -> Trivy scan -> push both images to ECR
   |
   v
Jenkins commits the new image tags to
   kubernetes/backend/deployment.yaml
   kubernetes/frontend/deployment.yaml
   |
   v
Argo CD detects the commit and syncs the cluster
   |
   v
Amazon EKS (namespace: student-app)
   |
   +--> student-frontend (Nginx UI) --- LoadBalancer Service ---> Browser
   |         | /api/* and /healthz
   |         v
   +--> student-backend (Spring Boot API)  [internal Service "backend"]
   |         | JDBC: DB_HOST, DB_NAME, DB_USER, DB_PASSWORD
   |         v
   +--> MySQL 8.4 (student_db)  [internal Service "mysql" + 5 GiB persistent volume]
```

| Tool | Purpose |
|---|---|
| Docker Compose | Runs the whole app on your own computer or a single server for development |
| Jenkins | Runs the CI pipeline and writes the new image tags to Git |
| Docker | Builds the API and UI images |
| SonarQube + SonarScanner | Code quality and security analysis of the API |
| Trivy | Scans both images for vulnerabilities |
| Amazon ECR | Stores the two images (student-backend, student-frontend) |
| Argo CD | Deploys the manifests in kubernetes/ to the cluster |
| Amazon EKS | Runs the UI, API and MySQL |

## Repository structure

```
student-registration-app/
  back-end/                Java 21 / Spring Boot REST API, tests, Maven Wrapper, Dockerfile
  front-end/               HTML, CSS, JavaScript, default.conf (Nginx /api proxy), UI Dockerfile
  kubernetes/
    namespace.yaml
    backend/               API Deployment and internal Service (name: backend)
    frontend/              UI Deployment and public LoadBalancer Service (name: student-frontend)
    database/              MySQL Deployment, Service (name: mysql), PVC, Secret template
  docker-compose.yml       Local run: MySQL + API + UI
  .env                     Local passwords, created by you (ignored by Git, never committed)
  Jenkinsfile
  README.md
```

How this app is wired:

- The browser only talks to the UI. The frontend JavaScript calls the relative address `/api/students`, with no IP address or `localhost` in the code. The UI's Nginx (`front-end/default.conf`, copied into the image by the UI Dockerfile) forwards `/api/*` to `http://backend:8080/` and removes the `/api` prefix, because the API serves `/students`. The API is never exposed publicly and needs no CORS.
- The same UI image runs in Docker Compose and in Kubernetes, because the API is called `backend` in both places.
- The API reads its database settings from `DB_HOST`, `DB_NAME`, `DB_USER` and `DB_PASSWORD`. The same variables work in Docker Compose and in Kubernetes.
- Two ECR repositories, two images tagged per build, two manifests updated per build, a database that needs a Secret and a persistent volume, and an Argo CD Application that must read subfolders.

## Order of work

1. Run it locally with Docker Compose (optional, section 0)
2. Prerequisites and ECR repositories (section 1)
3. Install tools on the Jenkins server (section 2)
4. Connect kubectl and install Argo CD (section 3)
5. Configure Jenkins and create the pipeline job (sections 4 and 5)
6. Run the pipeline until it is green (section 6.1)
7. Prepare the cluster: namespace, Secret, storage class, subnet tags, public Service (sections 6.2 to 6.6)
8. Create the Argo CD Application (section 6.7)
9. Check the pods and open the application (sections 6.8 and 7)

## Values used in this guide

Set these in every new terminal session:

```
export AWS_REGION=ap-south-1
export CLUSTER_NAME=charming-electro-sculpture
export NAMESPACE=student-app
```

Whenever a command contains text in `<angle brackets>`, replace it with your real value and remove the brackets. Never paste YAML straight into the terminal; YAML goes in files.

## 0. Run locally with Docker Compose

You need Docker with the Compose plugin. Check with `docker compose version`. On Ubuntu, if it says "unknown command", run `apt install -y docker-compose-v2`.

Run every command from inside the project folder (`cd ~/student-registration-app`).

**1. Create the database volume.** The compose file uses an external volume, so it must exist before you start:

```
docker volume create student-mysql-data
```

If you skip this, `docker compose up` stops with `external volume "student-mysql-data" not found`.

**2. Create your local password file.** `.env` is ignored by Git, so it never gets committed. First list the variables the compose file expects:

```
grep -o '\${[^}]*}' docker-compose.yml | sort -u
```

Then create `.env` with one line per variable, using exactly those names. For example:

```
DB_NAME=student_db
DB_USER=student_user
DB_PASSWORD=choose-a-password
DB_ROOT_PASSWORD=choose-another-password
```

`DB_USER` must not be `root`. If the command prints nothing, the compose file does not use variables and you can skip `.env`.

**3. Build and start everything:**

```
docker compose up --build -d
docker compose ps
```

The first start takes a minute or two. The API may restart once while MySQL initializes; this is normal. All three containers (mysql, backend, frontend) should show `Up`.

| What | Address |
|---|---|
| Web page | http://localhost:5500 |
| API directly | http://localhost:8080/students |
| API through the UI proxy | http://localhost:5500/api/students |
| UI health check | http://localhost:5500/healthz |

On a server such as EC2, replace `localhost` with the server's public IP and allow inbound TCP 5500 in the instance's security group. The browser does not need port 8080, because the UI's Nginx forwards `/api/*` to the API.

Useful commands:

```
docker compose logs -f backend          # follow the API log
docker compose ps -a                    # show all containers, including stopped ones
docker compose down                     # stop, keep the database data
docker compose up --build -d            # rebuild and start after code changes
docker volume rm student-mysql-data     # delete the database data (stop the app first)
```

If the API log says `Access denied for user`, the volume was created with other passwords. Run:

```
docker compose down
docker volume rm student-mysql-data
docker volume create student-mysql-data
docker compose up --build -d
```

After pulling new code on a server, run `git pull` and then `docker compose up --build -d`.

## 1. Prerequisites

- An AWS account and an IAM user or role allowed to use ECR, EKS and EC2.
- An Ubuntu EC2 instance for Jenkins and SonarQube, with several GB of RAM and at least 20 GB of disk. Open ports 8080 (Jenkins) and 9000 (SonarQube) only to your own IP.
- An Amazon EKS cluster in the same region (EKS Auto Mode is used here).
- A GitHub personal access token with write access to this repo.

Create the two ECR repositories. The pipeline fails with `repository does not exist` without them:

```
aws ecr create-repository --repository-name student-backend --image-tag-mutability IMMUTABLE --region $AWS_REGION
aws ecr create-repository --repository-name student-frontend --image-tag-mutability IMMUTABLE --region $AWS_REGION
```

Immutable tags are safe here because every build pushes a new unique tag.

## 2. Install the tools on the Jenkins EC2 instance

If you already built this server for another project, skip to section 3. Maven runs inside a Docker container (`maven:3.9-eclipse-temurin-21`), so the server needs Docker but no Maven or JDK for the build itself. Java is still needed for the SonarScanner (installed below).

**Jenkins:** install it from https://www.jenkins.io/doc/book/installing/linux/#debianubuntu

**Docker** (Jenkins builds images with it):

```
sudo apt-get update
sudo apt install -y docker.io
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

**SonarQube** (container; create a token after first login):

```
docker run -d --name sonarqube --restart unless-stopped -p 9000:9000 sonarqube:latest
```

**SonarScanner CLI:**

```
sudo apt update
sudo apt install -y curl unzip openjdk-21-jdk
cd /tmp
curl -fSL https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.2.0.6438-linux-x64.zip -o sonar-scanner.zip
sudo unzip -o sonar-scanner.zip -d /opt
sudo ln -sfn /opt/sonar-scanner-8.2.0.6438-linux-x64 /opt/sonar-scanner
echo 'export PATH="/opt/sonar-scanner/bin:$PATH"' | sudo tee /etc/profile.d/sonar-scanner.sh
source /etc/profile.d/sonar-scanner.sh
sudo -u jenkins /opt/sonar-scanner/bin/sonar-scanner --version
```

**Trivy:**

```
sudo apt-get update
sudo apt-get install -y wget gnupg lsb-release
sudo mkdir -p /etc/apt/keyrings
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /etc/apt/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install -y trivy
```

**AWS CLI v2:**

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws configure
```

**kubectl:**

```
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
```

**Helm 3** (installs Argo CD):

```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

## 3. Connect kubectl to EKS and install Argo CD

```
aws eks update-kubeconfig --region $AWS_REGION --name $CLUSTER_NAME
kubectl get nodes
aws eks describe-cluster --name $CLUSTER_NAME --region $AWS_REGION --query 'cluster.computeConfig.enabled'
```

The last command prints `true` for EKS Auto Mode, which changes the load balancer and storage setup below.

If kubectl times out with `dial tcp 172.x.x.x:443: i/o timeout`, the cluster's API endpoint is private and your server cannot reach it. See the first row of the troubleshooting table (section 10).

Add the Argo repository first, then install:

```
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd --namespace argocd --create-namespace
kubectl get pods -n argocd
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Wait until the Argo CD pods are Running. The password command prints the first admin password (username `admin`).

To open the Argo CD web page, run the port-forward in a second terminal and leave it running, because it blocks that terminal until you press Ctrl+C:

```
kubectl port-forward --address 0.0.0.0 \
  svc/argocd-server -n argocd 8081:443
```

Open `https://<ec2-public-ip>:8081` in your browser. Allow inbound TCP 8081 in the instance's security group for your own IP only. Chrome warns "Your connection is not private" because of a self-signed certificate; click Advanced, then Proceed. The web page is optional; all steps below work with kubectl.

## 4. Configure Jenkins

**Plugins:** Pipeline, Git, SonarQube Scanner, CloudBees AWS Credentials, JUnit.

**SonarQube token:** log in to `http://<sonarqube-host>:9000`, open My Account, Security, and generate a token. In Jenkins add it as a Secret text credential with ID `sonar-token`.

**SonarQube server:** Manage Jenkins, System, SonarQube servers. Name it exactly `SonarQubeServer`, set the URL, select `sonar-token`. A `401 Unauthorized` in the Sonar stage means this is missing or wrong.

**Credentials:**

- `git-cred`: GitHub username plus a personal access token with write access.
- `aws-cred`: AWS access key and secret for the account that owns the ECR repositories.

**Pipeline job:** Definition Pipeline script from SCM, Git, repository `https://github.com/Naziya-2910/student-registration-app.git`, branch `main`, credentials `git-cred`, script path `Jenkinsfile`.

## 5. The pipeline

The Jenkinsfile in the repo root runs these stages:

| Stage | What it does |
|---|---|
| Checkout | Clones main from GitHub |
| Set Image Tag | One tag for both images: `<build number>-<short commit hash>` |
| Maven Build and Test | Runs `mvn clean verify` for back-end/ inside a Maven container; a failing test stops the build |
| SonarQube Analysis | Analyses the API source |
| Build Docker Images | Builds student-backend and student-frontend |
| Image Scan | Saves Trivy reports, then checks for fixable CRITICAL vulnerabilities in either image (see the Trivy gate below) |
| Push to ECR | Logs in to ECR and pushes both images |
| Update GitOps Repo | Writes the new tag into both deployment manifests, commits as Jenkins with `[skip ci]`, and pushes to main |

Why the last stage exists: Argo CD only deploys what is in Git. The commit that changes the image tags is what triggers each deployment, and it gives you release history and rollback by reverting a commit.

Each deployment manifest must contain exactly one `image:` line, because the pipeline replaces every `image:` line in the file.

The API test starts the whole Spring application, so it needs a database. The Maven stage starts a temporary MySQL container (`mysql:8.4`, reachable as host `mysql` on a private Docker network) before the tests and removes it afterwards, so the Jenkins server does not need MySQL installed. If the optional H2 test files (`back-end/src/test/resources/application.properties` and the H2 dependency in `pom.xml`) are also in the repo, the tests use H2 instead and the temporary MySQL simply sits unused.

### The Trivy gate

The Jenkinsfile has this line in its environment block:

```
TRIVY_EXIT_CODE = '0'
```

- `'0'`: Trivy lists the CRITICAL findings and saves the reports, but the build continues. Use this for learning and testing.
- `'1'`: any fixable CRITICAL finding fails the build, and the push and deploy stages are skipped. Use this for real use.

The API image can fail this gate because of the Spring Boot version in `back-end/pom.xml`. The proper fix is to raise the Spring Boot version in the `<parent>` block of `pom.xml` to a current release, then set `TRIVY_EXIT_CODE` back to `'1'`.

## 6. Deploy to the cluster

### 6.1 Confirm the pipeline is green

In Jenkins, all stages must be green. Then check that both images are in ECR, and that GitHub has a new commit named `Update image tags to ... [skip ci]` on main:

```
aws ecr describe-images --repository-name student-backend --region $AWS_REGION --query 'imageDetails[].imageTags' --output text
aws ecr describe-images --repository-name student-frontend --region $AWS_REGION --query 'imageDetails[].imageTags' --output text
```

Do not create the Argo CD Application before this succeeds. Until the pipeline has run, the deployment files have no real image tag (they contain `PLACEHOLDER`) and pods fail with `ImagePullBackOff`.

### 6.2 Check kubernetes/namespace.yaml

It must hold the real name, not a placeholder. Kubernetes rejects uppercase names, and Argo CD shows OutOfSync otherwise:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: student-app
```

### 6.3 Create the namespace and the database Secret

The API and MySQL both read the Secret `mysql-credentials`. Do not apply `kubernetes/database/secret.yaml`; it is a placeholder template.

```
kubectl create namespace $NAMESPACE
```

If this prints `AlreadyExists`, that is fine; go on. Then check the Secret:

```
kubectl get secret mysql-credentials -n $NAMESPACE
```

If it says `NotFound`, create it with your own passwords:

```
kubectl create secret generic mysql-credentials -n $NAMESPACE \
  --from-literal=DB_USER=student_user \
  --from-literal=DB_PASSWORD='choose-a-password' \
  --from-literal=MYSQL_ROOT_PASSWORD='choose-another-password'
```

The keys must be exactly `DB_USER`, `DB_PASSWORD` and `MYSQL_ROOT_PASSWORD`, and `DB_USER` must not be `root`. Confirm them with:

```
kubectl describe secret mysql-credentials -n $NAMESPACE
```

Also check for leftovers from an earlier attempt. An old database volume keeps its old passwords:

```
kubectl get all,pvc -n $NAMESPACE
```

You want `No resources found`. If old pods or a `mysql-data` volume are listed, delete them before continuing.

### 6.4 Storage class for the database volume (EKS Auto Mode)

MySQL asks for a 5 GiB volume (`mysql-data`). If the cluster has no default StorageClass, the pod stays Pending. Create one:

```
cat <<'EOF' | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: auto-ebs-sc
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.eks.amazonaws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  encrypted: "true"
EOF
```

### 6.5 Tag the subnets for the load balancer

Tag the cluster's public subnets so the load balancer can be placed in them:

```
SUBNETS=$(aws eks describe-cluster --name $CLUSTER_NAME --region $AWS_REGION --query 'cluster.resourcesVpcConfig.subnetIds' --output text)
aws ec2 create-tags --region $AWS_REGION --resources $SUBNETS \
  --tags Key=kubernetes.io/role/elb,Value=1 Key=kubernetes.io/cluster/$CLUSTER_NAME,Value=shared
aws ec2 describe-subnets --region $AWS_REGION --subnet-ids $SUBNETS --query 'Subnets[].{ID:SubnetId,Tags:Tags}' --output json | cat
```

The tags are per cluster, so repeat this for any new cluster. If your cluster also has private subnets, tag only the public ones, otherwise the internet-facing load balancer can end up in a private subnet and be unreachable.

### 6.6 Check the public UI Service

Only the UI Service is public. `kubernetes/frontend/service.yaml` must look like this:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: student-frontend
  namespace: student-app
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  loadBalancerClass: eks.amazonaws.com/nlb
  selector:
    app: student-frontend
  ports:
    - name: http
      port: 80
      targetPort: http
```

`loadBalancerClass` hands the Service to EKS Auto Mode, and the annotation makes the load balancer internet-facing (the default is internal and cannot be opened from a browser).

The other two Services do not change: `kubernetes/backend/service.yaml` (name `backend`, ClusterIP) and `kubernetes/database/service.yaml` (name `mysql`, ClusterIP). Do not rename `backend`, because the UI's Nginx proxies `/api/*` to `http://backend:8080`.

Do this check before creating the Argo CD Application. `loadBalancerClass` cannot be changed on an existing Service, so if the Service was already created without it, delete it after fixing the file and let Argo CD recreate it:

```
kubectl delete service student-frontend -n $NAMESPACE
```

### 6.7 Create the Argo CD Application

The kubernetes folder has subfolders, so the Application needs `recurse`, and it must exclude the placeholder Secret so Argo CD does not overwrite the real one:

```
cat > student-app.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: student-registration
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Naziya-2910/student-registration-app.git
    targetRevision: main
    path: kubernetes
    directory:
      recurse: true
      exclude: '**/secret.yaml'
  destination:
    server: https://kubernetes.default.svc
    namespace: student-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
EOF
kubectl apply -f student-app.yaml
```

The Application tells Argo CD which repo, branch and folder to watch and where to deploy. Without it Argo CD does nothing. If the repository is private, add its credentials in Argo CD first (Settings, Repositories).

### 6.8 Check the deployment

```
kubectl get application student-registration -n argocd
kubectl get pods,svc,pvc -n student-app
```

You want `mysql`, `student-backend` and `student-frontend` all Running, the `mysql-data` volume Bound, and Synced / Healthy in Argo CD. The API may restart a few times while MySQL starts; this is normal if it settles.

Check that each Service has a pod behind it:

```
kubectl get svc,endpoints -n student-app
```

Every Service must show a pod address under ENDPOINTS. `<none>` means the Service selector or port name does not match the deployment.

## 7. Open the application

Get the load balancer DNS name:

```
kubectl get service student-frontend -n student-app
kubectl get service student-frontend -n student-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}{"\n"}'
```

The name ends in `.elb.amazonaws.com`. If EXTERNAL-IP shows `<pending>`, wait 2 to 5 minutes, then check:

```
kubectl describe service student-frontend -n student-app | tail -8
```

You want a `SuccessfullyReconciled` event. Then confirm the load balancer is public and active:

```
aws elbv2 describe-load-balancers --region $AWS_REGION --query 'LoadBalancers[?contains(LoadBalancerName,`k8s-student`)].{Name:LoadBalancerName,Scheme:Scheme,State:State.Code}' --output table
```

Scheme must be `internet-facing` and State must be `active`. Open `http://<hostname>/`. Use http, not https.

Check the API through the UI proxy:

```
curl http://<hostname>/healthz
curl http://<hostname>/api/students
```

Register a student:

```
curl -X POST http://<hostname>/api/students -H 'Content-Type: application/json' \
  -d '{"name":"Asha Rao","email":"asha@example.com","phone":"9876543210","course":"AWS"}'
```

The answer is `Student registered successfully: Asha Rao`, and the student then shows up in the list and on the web page.

Alternative without a load balancer: `kubectl port-forward --address 0.0.0.0 svc/student-frontend -n student-app 8082:80`, then open `http://<ec2-public-ip>:8082/` (allow port 8082 in the instance's security group for your IP).

## 8. Test the whole flow

1. On GitHub, change a visible line in `front-end/` (for example the page title) and commit to main. Do not edit the deployment manifests; Jenkins changes them.
2. Click Build Now in Jenkins.
3. When it finishes, both deployment files show a new Jenkins commit like `Update image tags to 3-abc1234 [skip ci]`.
4. Argo CD rolls out within about 3 minutes. To speed it up:

```
kubectl annotate application student-registration -n argocd argocd.argoproj.io/refresh=hard --overwrite
```

5. Confirm the new images are running:

```
kubectl get pods -n student-app
kubectl get deployment -n student-app -o wide
```

6. Reload the page with Ctrl+Shift+R.

Students are stored in MySQL on the persistent volume, so they survive pod restarts. Restart the API pod (`kubectl rollout restart deployment/student-backend -n student-app`) and check that your students are still there.

## 9. Optional: use Amazon RDS instead of in-cluster MySQL

The API only reads `DB_HOST`, `DB_NAME`, `DB_USER` and `DB_PASSWORD`, so no code change is needed:

1. Create a MySQL RDS instance in the same VPC as the cluster, with a database named `student_db`.
2. Allow port 3306 from the cluster nodes' security group.
3. Set `DB_HOST` in `kubernetes/backend/deployment.yaml` to the RDS endpoint, and put the RDS user and password in `mysql-credentials`.
4. Remove `kubernetes/database/` (or its Deployment, Service and PVC) from Git. With `prune: true` Argo CD deletes them.

Hibernate (`ddl-auto=update`) creates the table. RDS charges while it runs, even when idle.

## 10. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| kubectl or helm: `dial tcp 172.x.x.x:443: i/o timeout` | The cluster API endpoint is private and the server's security group is not allowed on port 443 | Allow the server's security group into the cluster security group on 443, or enable the public endpoint restricted to your IP, then run `aws eks update-kubeconfig` again |
| `error: You must be logged in to the server (Unauthorized)` | Your IAM user has no EKS access entry | Create an access entry and attach `AmazonEKSClusterAdminPolicy` |
| `bash: syntax error near unexpected token 'newline'` | A `<placeholder>` was typed literally | Replace it, brackets included, with the real value |
| `apiVersion:: command not found` | YAML pasted into the terminal | Put YAML in a file or on GitHub |
| `namespaces "student-app" already exists` | Namespace created earlier | Harmless; skip that command |
| `secrets "mysql-credentials" not found` | Secret not created yet | Create it (section 6.3) |
| Jenkins Maven stage fails with `Failed to load ApplicationContext` or `UnknownHostException: mysql` | The test cannot reach its database | Check the console log for the temporary MySQL container: the stage prints `Waiting for the temporary MySQL...` and its last log lines if it does not start. Make sure the jenkins user can run docker and can pull `mysql:8.4` |
| Jenkins Sonar stage: `HTTP 401 Unauthorized` | No valid SonarQube token | Create a token, store it as `sonar-token`, set it on `SonarQubeServer` |
| Jenkins Sonar stage: `sonar-scanner: not found` | SonarScanner is not in /opt/sonar-scanner | Install it (section 2) |
| Jenkins push fails: `repository does not exist` | An ECR repository is missing in this account or region | Create both repositories (section 1) |
| Build shows FAILURE at Image Scan, later stages skipped | `TRIVY_EXIT_CODE` is `'1'` and an image has a fixable CRITICAL vulnerability | Upgrade the dependency or base image, or set `TRIVY_EXIT_CODE = '0'` for testing; reports are archived as build artifacts |
| `No such image ...` in the post step | Cleanup looked for images that were never tagged because the push was skipped | Harmless |
| Pod `ImagePullBackOff`, event `not found` | Tag not in ECR, or the manifest still says `PLACEHOLDER` | Run the pipeline; check both repositories have the tag |
| Pod `ImagePullBackOff`, event `denied` | Node role cannot pull from ECR | Attach `AmazonEC2ContainerRegistryPullOnly` to the node role |
| MySQL pod Pending, PVC Pending | No default StorageClass | Create it (section 6.4) |
| API CrashLoopBackOff, log says `Access denied for user` | An old `mysql-data` volume keeps the old passwords | Delete the Deployment and PVC, recreate the Secret, let Argo CD recreate them |
| API CrashLoopBackOff, other errors | Cannot reach MySQL, or Secret missing or wrong keys | Check `kubectl logs deployment/student-backend -n student-app`, the `mysql` Service, and the Secret keys |
| MySQL pod CrashLoopBackOff, log says `MYSQL_USER="root"` | `DB_USER` in the Secret is `root` | Use another user name, such as `student_user` |
| Web page loads but the list stays empty, `/api/students` returns 502 or 504 | The API is not ready yet, or the Service `backend` has no endpoints | Check `kubectl get pods,endpoints -n student-app` |
| Service ENDPOINTS `<none>` | Selector or port name does not match the deployment | Compare `selector` and `targetPort` with the deployment's labels and container port names |
| Argo CD overwrote the Secret | `secret.yaml` was not excluded | Add `exclude: '**/secret.yaml'` and recreate the Secret |
| Argo CD OutOfSync: `Namespace "NAMESPACE" is invalid` | Placeholder in namespace.yaml | Set `name: student-app` |
| Service EXTERNAL-IP `<pending>`, `Evaluated 0 subnets` | Subnets lack load balancer tags | Tag them (section 6.5) |
| Still `<pending>` on EKS Auto Mode | Missing `loadBalancerClass` or annotation | Fix service.yaml, delete the Service, refresh |
| Browser `ERR_CONNECTION_REFUSED` | `https://` used, load balancer still starting, or no healthy pod | Use `http://`, wait, check pods |
| Browser `ERR_TIMED_OUT` | Load balancer is internal, still provisioning, has no healthy targets, or your own network blocks port 80 | Run the checks below |
| Docker Compose: `docker compose` says `unknown command` | The Compose plugin is not installed | `apt install -y docker-compose-v2`, then check `docker compose version` |
| Docker Compose: `external volume "student-mysql-data" not found` | The external volume was never created | `docker volume create student-mysql-data`, then `docker compose up --build -d` |
| Docker Compose: `variable is not set` warnings, MySQL will not start | `.env` file missing or a variable name does not match | Create `.env` with the names printed by `grep -o '\${[^}]*}' docker-compose.yml \| sort -u` |
| Docker Compose: API log says `Access denied for user` | The `student-mysql-data` volume was created with other passwords | `docker compose down`, `docker volume rm student-mysql-data`, `docker volume create student-mysql-data`, then `docker compose up --build -d` |
| Docker Compose: web page shows `Unable to register student. Please try again.` | The frontend calls `localhost:8080` or a hardcoded IP, or the Nginx proxy is missing | `front-end/script.js` must call `/api/students`, and `front-end/default.conf` must be copied into the image by the Dockerfile; rebuild with `docker compose up --build -d` |
| Docker Compose: page loads from the server's IP but cannot be reached | Port 5500 is not open | Allow inbound TCP 5500 in the instance's security group |

### Checks for ERR_TIMED_OUT

```
# 1. Scheme must be internet-facing and State active
aws elbv2 describe-load-balancers --region $AWS_REGION --query 'LoadBalancers[?contains(LoadBalancerName,`k8s-student`)].{Scheme:Scheme,State:State.Code}' --output table

# 2. The frontend pod must be Running, with an endpoint
kubectl get pods -n student-app
kubectl get endpoints student-frontend -n student-app

# 3. Targets must be healthy
TG=$(aws elbv2 describe-target-groups --region $AWS_REGION --query 'TargetGroups[?contains(TargetGroupName,`k8s-student`)].TargetGroupArn' --output text)
aws elbv2 describe-target-health --region $AWS_REGION --target-group-arn $TG --output table

# 4. Test from the Jenkins server (replace the hostname)
curl -m 10 -I http://<hostname>/
```

- Scheme is `internal`: fix service.yaml (section 6.6), delete the Service, let Argo CD recreate it.
- State is `provisioning`: wait 3 to 5 minutes.
- Targets `unhealthy` or `initial` for a long time: check the frontend pod and the node security group.
- curl works on the server but not in your browser: your own network or firewall may block port 80; try another network or a phone hotspot.

To see why an Argo CD sync fails:

```
kubectl get application student-registration -n argocd -o jsonpath='{range .status.resources[*]}{.kind}{"\t"}{.name}{"\t"}{.status}{"\t"}{.health.status}{"\n"}{end}'
kubectl get application student-registration -n argocd -o jsonpath='{.status.operationState.phase}{"\n"}{.status.operationState.message}{"\n"}'
```

## 11. Security notes

- Never commit tokens, AWS keys or passwords. Keep them in Jenkins credentials, Kubernetes Secrets and your local `.env`.
- Kubernetes Secret values committed to Git are not secure; create `mysql-credentials` by hand or use a secrets manager integration.
- Restrict ports 8080 (Jenkins), 8081 (Argo CD port-forward), 9000 (SonarQube) and any NodePort to your own IP.
- The pipeline pushes to main; use a token limited to this repository.
- Do not leave `TRIVY_EXIT_CODE = '0'` on a real deployment: images with known critical vulnerabilities would be pushed and deployed.
- If SonarQube's public IP changes after a restart, update the server URL in Jenkins, or give the instance an Elastic IP.
- The browser now calls the API through the UI's Nginx on the same address, so the `@CrossOrigin(origins = "*")` annotation in StudentController is no longer needed. After you have confirmed the app works through the proxy, remove it so other websites cannot call the API from a browser.
- Do not commit student data. Delete `database scripts/student_db.sql` from the repo: it holds real-looking email addresses and a phone number, and the API creates the table itself.
- Create the GitHub personal access token with only the access this repository needs, and never paste it into chat or commit it.

## 12. Cleanup

EKS, nodes, load balancers, EBS volumes and ECR images all cost money while they exist.

```
kubectl delete application student-registration -n argocd
```

With `prune: true` this removes the workloads and the Service, which releases the load balancer. The MySQL volume may remain; delete the PVC to remove the data:

```
kubectl delete pvc mysql-data -n student-app
```

Delete the rest by hand in AWS when finished: the EKS cluster, the Jenkins EC2 instance, both ECR repositories and the subnet tags.
