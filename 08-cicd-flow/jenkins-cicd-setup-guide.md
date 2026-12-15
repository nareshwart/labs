# Jenkins CI/CD Pipeline Setup Guide

Use these steps to set up and run the Jenkins pipelines in `jenkins/jenkinsfile-1` through `jenkins/jenkinsfile-5` on one Ubuntu VM. You will install Jenkins, Java, Maven, Git, Docker, and a single-node Kubernetes cluster on that VM. Your VM will act as both the Jenkins controller and the Kubernetes control plane, so you will not need a separate Jenkins agent or Kubernetes worker.

You will progress through five pipelines: build and package; build and publish a Docker image; deploy to `dev`; deploy to `dev` and `qa`; and deploy through `dev`, `qa`, then `prod` after manual approval.

> **Security warning:** When you run builds on the Jenkins controller, the `jenkins` account needs Docker access and deployment access to the Kubernetes `dev` namespace. Docker access is effectively root access to the VM. Use a disposable VM, restrict who can access Jenkins, never give the pipeline an administrator kubeconfig, and do not use this arrangement for production.

## What you need

- An Ubuntu Server 24.04 LTS VM with internet access. Use at least 4 vCPUs, 8 GB RAM, and 50 GB disk space for this combined Jenkins, build, and Kubernetes setup.
- An account on the VM that can run `sudo`.
- A GitLab account or access to the project repository.
- A Docker Hub account and permission to publish an image in its namespace.
- Read access to the CD repository.
- A computer with a web browser and SSH client.

Use Ubuntu 24.04 for the commands below. Replace `VM_PUBLIC_IP` and `devops` in the examples with your VM's public IP address and SSH username.

## 1. Create and secure the VM

In your cloud provider, create an Ubuntu Server 24.04 LTS VM. In its firewall or security-group settings:

- Allow SSH (TCP port 22) only from your own IP address.
- Allow Jenkins (TCP port 8080) only from your own IP address.
- Do not expose the Kubernetes API (TCP port 6443) to the internet. Jenkins will connect to the API on `127.0.0.1`.
- Do not expose the Docker daemon on TCP ports 2375 or 2376.
- Allow outbound internet access, especially HTTPS (TCP port 443), so the VM can download packages, clone the repository, and contact Docker Hub.
- The CD manifests use NodePort `30002`. Leave it closed to the internet unless you intentionally want to access the application remotely; if opened, restrict it to your IP address.

Connect to the VM:

```bash
ssh devops@VM_PUBLIC_IP
```

## 2. Install Java, Git, and Maven

Your application and Jenkins require Java 21. Install Maven and Git as system commands so your pipeline can call them directly.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl fontconfig git maven openjdk-21-jdk wget
```

Confirm the commands are available:

```bash
java -version
mvn -version
git --version
```

Confirm that `java -version` and `mvn -version` report Java 21, and that Maven is using that Java version.

## 3. Install Jenkins LTS

Add the official Jenkins LTS package repository and install Jenkins:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ \
  | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

Confirm the status shows `active (running)`. If it does not, check the service log:

```bash
sudo journalctl -u jenkins --no-pager -n 100
```

## 4. Unlock Jenkins and create your administrator account

On your computer, open:

```text
http://VM_PUBLIC_IP:8080
```

If you cannot or do not want to expose port 8080, you can instead create an SSH tunnel from your computer:

```bash
ssh -L 8080:localhost:8080 devops@VM_PUBLIC_IP
```

Keep that SSH session open, then open `http://localhost:8080` in your browser.

On the Jenkins unlock page, get the initial password on the VM:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Paste that password into the browser. Choose **Install suggested plugins**, wait for the installation to finish, then create your Jenkins administrator account and complete the setup wizard.

## 5. Install the Jenkins plugins used by the pipeline

In Jenkins, open **Manage Jenkins → Plugins → Available plugins**. Search for and install these plugins if they are not already installed:

| Plugin | Used for |
|---|---|
| Pipeline | Running declarative Jenkins pipelines |
| Git | Checking out the GitLab repository |
| Docker Pipeline | The `withDockerRegistry` step used to log in to Docker Hub |
| Warnings Next Generation | The Checkstyle `recordIssues` step |
| Coverage | The JaCoCo `recordCoverage` step |
| JUnit | Publishing test results |
| Credentials Binding | Supplying the kubeconfig Secret file to the deployment stage |
| Pipeline: Input Step | The manual production approval in `jenkinsfile-5` |

Install the selected plugins and restart Jenkins if prompted. The suggested plugins may already include some of them. The Kubernetes setup instructions linked in Step 10 install `kubectl`, so you do not need a separate Kubernetes CLI Jenkins plugin.

## 6. Allow the pipeline to run on the Jenkins VM

Because you are running everything on one VM, the pipeline uses `agent any`. You do not need to create or connect a separate agent.

In Jenkins, open **Manage Jenkins → Nodes → Built-In Node → Configure** and make sure **Number of executors** is at least `1`. Save the configuration.

## 7. Install Docker Engine

Add Docker's official Ubuntu package repository:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Verify Docker can run a test container:

```bash
sudo docker run hello-world
```

Your pipeline runs Docker commands as the Linux `jenkins` user, not as `root`. Add that user to Docker's group and restart Jenkins to apply the new group membership:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins -H docker info
```

Confirm the last command displays Docker server information. Membership in the `docker` group effectively grants root-level control of the VM, so only do this on your isolated VM.

## 8. Create a Docker Hub repository and access token

1. Sign in to Docker Hub and create a repository named `it-services-portal` in the account or organization where you are allowed to publish. For the simplest setup, make it public so the Kubernetes node can pull the image without a separate image-pull secret.
2. Create a Docker Hub access token with read and write permissions for the repository. Use a token rather than your account password.
3. Keep the token private. Do not put it in the Jenkinsfile, a shell command, or the Git repository.

The Docker-publishing pipelines use this image name by default and publish a unique tag made from the Jenkins job name and build number, along with `latest`:

```text
docker.io/lerndevops/it-services-portal:build-<JOB_NAME>-<BUILD_NUMBER>
```

If `lerndevops` is not your Docker Hub namespace, change `DOCKER_IMAGE` in `jenkins/jenkinsfile-2` through `jenkins/jenkinsfile-5` to your own image path, for example `docker.io/YOUR_DOCKERHUB_USERNAME/it-services-portal`. Also update the image in `k8s-deploy/releases/dev/deployment.yaml`, `k8s-deploy/releases/uat/deployment.yaml`, and `k8s-deploy/releases/prod/deployment.yaml` in the CD repository to that namespace. Create the Docker Hub repository under the same namespace.

## 9. Save Docker Hub credentials in Jenkins

In Jenkins, open **Manage Jenkins → Credentials → System → Global credentials → Add Credentials** and enter:

| Field | Value |
|---|---|
| Kind | Username with password |
| Username | Your Docker Hub username with permission to push to the repository |
| Password | Your Docker Hub access token |
| ID | `DOCKER_HUB_LOGIN` |
| Description | `Docker Hub push access` |

Save the credential. The ID must be exactly `DOCKER_HUB_LOGIN`, because the Jenkinsfile refers to that ID. Jenkins keeps the token in its credential store and supplies it to the Docker Pipeline plugin when publishing.

## 10. Set up your Kubernetes control plane

Follow the [Kubernetes Ubuntu/Debian setup instructions](https://github.com/lerndevops/kubernetes/blob/master/1-intall/install-kubernetes-v1.24-ubuntu-debian.md) to initialize the Kubernetes master on this VM. Although `v1.24` appears in the filename, the referenced scripts have been updated to install the latest Kubernetes version. Because you are using one VM, follow **Step 1: On Master Node Only** and skip **Step 2: On All Worker Nodes**.

You already installed Docker in Step 7, so do not install it a second time. Before running any downloaded installer scripts, review their contents and confirm they are appropriate for your VM.

The linked instructions install the container runtime, `kubeadm`, `kubelet`, and `kubectl`; initialize the control plane; configure your user's kubeconfig; and install Calico networking. Follow those steps, but do not use `--ignore-preflight-errors=all` to bypass kubeadm checks. Resolve the specific preflight errors instead.

After following the master-node steps, confirm the cluster is ready:

```bash
kubectl get nodes -o wide
kubectl get pods --namespace=kube-system
sudo -u jenkins -H kubectl version --client
```

Wait until the control-plane node shows `Ready` and the networking pods are running. Since this VM is also your only Kubernetes node, remove its control-plane scheduling taint so it can run your application:

```bash
kubectl describe nodes
```

If the node has the `node-role.kubernetes.io/control-plane:NoSchedule` taint, remove it:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

If it instead has the older `node-role.kubernetes.io/master:NoSchedule` taint, remove that taint:

```bash
kubectl taint nodes --all node-role.kubernetes.io/master-
```

Do not expose port 6443 to the public internet. Jenkins will use the API server address in your local kubeconfig; keep that address reachable from the VM and restrict access to the cluster API.

Create the `dev`, `qa`, and `prod` namespaces. You will give each namespace its own Jenkins deployment identity and credentials:

```bash
kubectl create namespace dev
kubectl create namespace qa
kubectl create namespace prod
```

## 11. Create restricted Kubernetes identities for Jenkins

Do not give Jenkins the administrator kubeconfig at `/etc/kubernetes/admin.conf`. Instead, create a separate service account and namespace-scoped Role for each environment. This lets you save separate credentials as `KUBECONFIG_DEV`, `KUBECONFIG_QA`, and `KUBECONFIG_PROD`.

The loop below creates a service account, Role, RoleBinding, and token Secret in each namespace. Run it as the user whose kubeconfig has cluster-admin access:

```bash
for namespace in dev qa prod; do
  service_account="jenkins-deployer-$namespace"
  kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ${service_account}
  namespace: ${namespace}
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-deployer
  namespace: ${namespace}
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["configmaps", "services"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["create"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["it-services-portal-secret"]
    verbs: ["get", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-deployer
  namespace: ${namespace}
subjects:
  - kind: ServiceAccount
    name: ${service_account}
    namespace: ${namespace}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: jenkins-deployer
---
apiVersion: v1
kind: Secret
metadata:
  name: jenkins-deployer-token
  namespace: ${namespace}
  annotations:
    kubernetes.io/service-account.name: ${service_account}
type: kubernetes.io/service-account-token
EOF
done
```

Kubernetes creates a long-lived token for each service account. Each RoleBinding limits its token to its own namespace, but the tokens are still sensitive: never commit them, and delete or rotate them when you no longer need them. Each Role lets its pipeline create Secrets and read or update only the named `it-services-portal-secret` object from the CD manifest. Since each account can also change workloads in its namespace, only give these Jenkins jobs to trusted users and keep real credentials out of the sample manifests.

Wait a few seconds for Kubernetes to populate the tokens. Check that all three exist without printing them:

```bash
for namespace in dev qa prod; do
  if kubectl -n "$namespace" get secret jenkins-deployer-token -o jsonpath='{.data.token}' | grep -q .; then
    echo "$namespace: token exists"
  else
    echo "$namespace: MISSING"
  fi
done
```

## 12. Create a least-privilege kubeconfig and save it in Jenkins

On the VM, create a separate kubeconfig for each namespace. These files contain the cluster CA and the matching restricted service-account token. Do not copy the administrator certificate or key into them:

```bash
KUBE_CA_DATA=$(kubectl config view --raw --minify \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
KUBE_API_SERVER=$(kubectl config view --minify \
  -o jsonpath='{.clusters[0].cluster.server}')

umask 077
for namespace in dev qa prod; do
  service_account="jenkins-deployer-$namespace"
  KUBE_TOKEN=$(kubectl -n "$namespace" get secret jenkins-deployer-token \
    -o jsonpath='{.data.token}' | base64 --decode)
  cat > "$HOME/jenkins-$namespace-kubeconfig" <<EOF
apiVersion: v1
kind: Config
clusters:
- name: single-node-cluster
  cluster:
    certificate-authority-data: ${KUBE_CA_DATA}
    server: ${KUBE_API_SERVER}
contexts:
- name: jenkins-${namespace}
  context:
    cluster: single-node-cluster
    namespace: ${namespace}
    user: ${service_account}
current-context: jenkins-${namespace}
users:
- name: ${service_account}
  user:
    token: ${KUBE_TOKEN}
EOF
done
```

Verify that each kubeconfig can access its namespace and patch Deployments:

```bash
for namespace in dev qa prod; do
  KUBECONFIG="$HOME/jenkins-$namespace-kubeconfig" \
    kubectl get services --namespace="$namespace"
  KUBECONFIG="$HOME/jenkins-$namespace-kubeconfig" \
    kubectl auth can-i patch deployments --namespace="$namespace"
done
```

Each `kubectl auth can-i` command should print `yes`.

Jenkins and Kubernetes are on the same VM, so `scp` is not needed for them to communicate. However, when you add a **Secret file** credential through Jenkins in a browser on your computer, the file chooser uploads a file from that computer. Copy the kubeconfig to your computer first:

```bash
scp devops@VM_PUBLIC_IP:~/jenkins-dev-kubeconfig \
  devops@VM_PUBLIC_IP:~/jenkins-qa-kubeconfig \
  devops@VM_PUBLIC_IP:~/jenkins-prod-kubeconfig .
```

If you are using a browser running on the VM itself, skip `scp` and select the three kubeconfig files directly.

In Jenkins, open **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**. Add three **Secret file** credentials:

| Field | Value |
|---|---|
| Kind | Secret file |
| File | The matching environment kubeconfig file |
| ID | `KUBECONFIG_DEV`, `KUBECONFIG_QA`, or `KUBECONFIG_PROD` |
| Description | `Kubernetes <namespace> deployment access` |

For each credential, select the matching file and use the exact ID shown. During deployment, each pipeline binds the relevant file to the `KUBECONFIG` environment variable. After you confirm Jenkins has saved all three credentials, remove the temporary kubeconfig files from your computer and the VM. Never put them in the application or CD repository.

On your computer (or wherever you copied the file):

```bash
rm -f ./jenkins-dev-kubeconfig ./jenkins-qa-kubeconfig \
  ./jenkins-prod-kubeconfig
```

On the VM:

```bash
rm -f ~/jenkins-dev-kubeconfig ~/jenkins-qa-kubeconfig \
  ~/jenkins-prod-kubeconfig
```

Your CD repository includes Kubernetes Secret manifests. Before you deploy, inspect the files under `k8s-deploy/releases/` and make sure they contain only disposable sample values. Never commit real passwords or production secrets to Git; use a secret manager or another protected secret-delivery method for real environments.

## 13. Create a Jenkins pipeline job

Choose which pipeline you want to run. Each file adds stages to the previous one:

Each file is a standalone Jenkins pipeline. Choose one as the job's Script Path; later files repeat the earlier stages and add more.

| Jenkinsfile | What it does |
|---|---|
| `jenkins/jenkinsfile-1` | Checkout, compile, Checkstyle, unit tests, coverage, and package |
| `jenkins/jenkinsfile-2` | Everything in file 1, plus Docker image build and push |
| `jenkins/jenkinsfile-3` | Everything in file 2, plus deployment to `dev` |
| `jenkins/jenkinsfile-4` | Everything in file 3, plus deployment to `qa` using the CD repo's UAT manifests |
| `jenkins/jenkinsfile-5` | Everything in file 4, then waits for manual approval before deploying to `prod` |

Configure your job to use the application project at `https://gitlab.com/lerndevops/it-services-portal.git`. Files 3–5 also check out deployment manifests from `https://gitlab.com/lerndevops/it-services-portal-cd.git`, branch `plain-yaml`.

In the QA stage, you will apply `k8s-deploy/releases/uat/` to the `qa` namespace. The manifest labels and application settings remain the UAT values; change those manifests if you need different QA settings.

1. In Jenkins, select **New Item**.
2. Enter a job name that identifies the pipeline, such as `it-services-portal-jenkinsfile-5`.
3. Select **Pipeline**, then select **OK**.
4. In the job configuration, find the **Pipeline** section.
5. For **Definition**, select **Pipeline script from SCM**.
6. For **SCM**, select **Git**.
7. Enter the repository URL: `https://gitlab.com/lerndevops/it-services-portal.git`.
8. For **Branch Specifier**, enter `*/main`.
9. Leave **Credentials** empty if both GitLab repositories are public. If either is private, create a Jenkins **Username with password** credential using a GitLab username and a GitLab token with `read_repository` permission. Give it the ID `GITLAB_READ_REPO`. Select it here when the application repository is private, and add it to the relevant `git` step in the Jenkinsfile. For example, the application checkout uses:

   ```groovy
   git branch: 'main',
       changelog: false,
       poll: false,
       credentialsId: 'GITLAB_READ_REPO',
       url: 'https://gitlab.com/lerndevops/it-services-portal.git'
   ```

   For a private CD repository, add the same `credentialsId` to its checkout, changing the branch and URL:

   ```groovy
   git branch: 'plain-yaml',
       changelog: false,
       poll: false,
       credentialsId: 'GITLAB_READ_REPO',
       url: 'https://gitlab.com/lerndevops/it-services-portal-cd.git'
   ```
10. Set **Script Path** to the Jenkinsfile you chose from the table above, for example `jenkins/jenkinsfile-5`.
11. Save the job.

Before you create the job, make sure the application repository contains the chosen Jenkinsfile and the project `Dockerfile` at its root. Your pipeline checks out application branch `main` and CD branch `plain-yaml`. If your CD repository is private, configure a GitLab read credential for that checkout too.

## 14. Run the pipeline and verify the deployment

Open the job and select **Build Now**. Open the running build and select **Console Output** to follow its progress.

When you select `jenkinsfile-5`, Jenkins runs these stages in order. The earlier files stop after the final stage listed in the pipeline table above:

1. **Checkout** — Jenkins checks out the application from GitLab.
2. **Compile** — Jenkins compiles your Java 21 project with Maven.
3. **Checkstyle** — Jenkins runs Checkstyle and records its report.
4. **Unit Test** — Jenkins runs your unit tests and publishes JUnit results.
5. **Code Coverage** — Jenkins generates JaCoCo data and checks the configured 80% line-coverage gate.
6. **Package** — Maven creates `target/it-services-portal.war`.
7. **Build & Push Docker Image** — Jenkins builds and publishes a unique job-name/build-number tag and `latest` to Docker Hub.
8. **Checkout CD Repository** — Jenkins checks out the `plain-yaml` branch containing your deployment manifests.
9. **Deploy to Dev** — Jenkins applies the CD repository's `k8s-deploy/releases/dev/` files to the `dev` namespace, sets the Deployment image to this build's unique tag, and waits for the rollout.
10. **Deploy to QA** — Jenkins applies the existing UAT manifests to `qa`, changes that Service's NodePort to `30003`, and waits for the rollout.
11. **Approve Production Deployment** — Jenkins pauses and waits for a person to approve promotion.
12. **Deploy to Production** — after approval, Jenkins applies the production manifests to `prod`, sets the image, and waits for the rollout.

Files 1–4 stop after their last listed stage. File 5 includes every stage, including the production approval gate.

Each environment uses a separate kubeconfig credential: `KUBECONFIG_DEV`, `KUBECONFIG_QA`, and `KUBECONFIG_PROD`. The CD repository assigns NodePort `30002` in each environment's Service manifest. The QA and production pipeline stages change the checked-out manifest to `30003` and `30004` respectively, because NodePorts must be unique across the cluster.

When the build succeeds, confirm that its job-name/build-number image tag is present in Docker Hub. Then, on the VM, check your Kubernetes resources:

```bash
kubectl get deployments,pods,services --namespace=dev
kubectl rollout status deployment/it-services-portal \
  --namespace=dev
```

Use NodePort `30002` to access the `dev` application from the VM:

```bash
curl -I http://127.0.0.1:30002/it-services-portal/login.jsp
```

For QA, use NodePort `30003`; for production, use `30004`. To access any environment from your computer, allow its NodePort from your IP in the VM firewall, then browse to `http://VM_PUBLIC_IP:<NODE_PORT>/it-services-portal/login.jsp`. Do not expose these ports broadly.

## Troubleshooting

- **Your build stays queued or says it cannot find an agent:** Confirm the Built-In Node has at least one executor and your pipeline uses `agent any`.
- **`mvn: command not found`:** Recheck `mvn -version` on the VM. Maven must be installed on this same VM because this setup runs on the built-in node.
- **Docker permission denied or cannot connect to the Docker daemon:** Check that Docker is running with `sudo systemctl status docker`, confirm `id jenkins` lists the `docker` group, and restart Jenkins after adding the group.
- **Docker Hub reports `unauthorized` or `denied`:** Confirm the `DOCKER_HUB_LOGIN` credential ID, token permissions, Docker Hub username, and image namespace. Make sure the repository exists and you have permission to push to it.
- **Your control-plane node is not `Ready`:** Check `kubectl get nodes`, `sudo systemctl status kubelet --no-pager`, and `sudo journalctl -u kubelet --no-pager -n 100`.
- **Kubernetes reports `Forbidden`:** Confirm the stage uses the credential for its namespace (`KUBECONFIG_DEV`, `KUBECONFIG_QA`, or `KUBECONFIG_PROD`) and that its matching RoleBinding exists. Do not fix this by giving Jenkins the administrator kubeconfig.
- **Kubernetes reports connection refused or a certificate error:** Confirm the API server is running and the `server` value in your Jenkins kubeconfig matches the reachable API address and its TLS certificate.
- **A pod reports `ImagePullBackOff`:** Confirm the image namespace/tag matches `DOCKER_IMAGE` and the Docker Hub repository is public. For a private Docker Hub repository, create an image-pull secret in the target namespace and add it to the pod spec in the CD manifest.
- **Your rollout uses an old image:** Publish a unique job-name/build-number tag and run `kubectl set image` with that same tag. Check the deployment stage's console output.
- **The CD checkout fails:** Confirm the GitLab URL and the `plain-yaml` branch. For a private CD repository, add a read-only GitLab credential to that checkout.
- **An app is not reachable:** Check the `it-services-portal-svc` and pod readiness in the target namespace. Use NodePort `30002` for dev, `30003` for QA, or `30004` for prod; verify the VM firewall only allows the intended source IP.
- **Docker cannot find `target/it-services-portal.war`:** Confirm the `Package` stage completed and review Maven output for an earlier failure.
- **The coverage stage fails its quality gate:** This pipeline requires at least 80% line coverage. Review the JaCoCo report and improve coverage, or agree on and deliberately change the threshold in the Jenkinsfile.
- **GitLab checkout fails:** Confirm the URL and branch. For a private project, configure credentials in the job's SCM settings and add the same credential ID to the Jenkinsfile's `git` step.

## References

- [Jenkins installation on Linux](https://www.jenkins.io/doc/book/installing/linux/)
- [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Kubernetes cluster setup instructions](https://github.com/lerndevops/kubernetes/blob/master/1-intall/install-kubernetes-v1.24-ubuntu-debian.md)
- [Kubernetes kubeadm installation documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Kubernetes service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Jenkins Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/)
- [Docker Hub](https://hub.docker.com/)
