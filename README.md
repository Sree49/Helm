Helm:

Commands:

Chart, Repo, Release

Helm helps you manage applications on a Kubernetes cluster.

Helm manages Helm Charts (YAML files bundled together) in Kubernetes.

A Helm chart is a collection of files that describe a set of Kubernetes resources. It acts as a package for your Kubernetes application, similar to a DEB or RPM file in Linux.

Components of a Chart:

Chart.yaml: Metadata about the chart (name, version, etc.). \
values.yaml: Default configuration values. \
templates/: Directory containing Kubernetes manifests as templates. \
charts/: Directory for chart dependencies. \
README.md: Optional documentation.

A Helm repository is a place where Helm charts are stored and shared. It’s similar to a package repository in Linux (like APT or YUM repos).

A Helm release is a specific instance of a chart that has been deployed to your Kubernetes cluster. You can think of it as a deployed version of your application.

helm repo add bitnami https://charts.bitnami.com/bitnami

helm repo update bitnami 

helm install <release-name> bitnami/nginx

helm search repo bitnami

helm search repo bitnami | grep nginx  

helm list

helm uninstall <release-name>

Preview: helm template my-nginx bitnami/nginx

Upgrade the release: helm upgrade my-nginx bitnami/nginx --set service.type=NodePort

Check the upgrade status: helm status my-nginx

helm rollback releasename revisionnumber 

helm install releasename  —debug —dry-run foldername

helm lint name

helm create name

Update data and then save to chart

helm package name

helm repo index .

helm show values repo/chart-name

helm install releasename repo/name -n namespace —set image.tag=3



Install ec2 and setup aws eks cluster:

1--Install kubectl

 sudo apt update
 
 sudo apt install curl
 
 curl -LO https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
 
 sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
 
 kubectl version --client

2--Install AWS Cli

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

sudo apt install unzip

unzip awscliv2.zip

sudo ./aws/install

aws --version

3--Installing  eksctl

curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

cd /tmp

sudo mv /tmp/eksctl /bin

eksctl version

add IAM role to ec2 instance- administrator access.

4--Setup Kubernetes using eksctl

Refer--https://github.com/aws-samples/eks-workshop/issues/734

eksctl create cluster --name python-app --region ap-southeast-2 --node-type t3.micro --nodes 3

5-- Verify Cluster with below command

kubectl get nodes

kubectl get svc

6-- Helm install

curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4

chmod 700 get_helm.sh

./get_helm.sh

helm version

helm create python-app

7-- Install docker

sudo apt install docker.io

docker login -u sreenija4363

docker build -t python-app .

docker tag python-app sreenija4363/python-flask-rest-api-project:python-app

docker push sreenija4363/python-flask-rest-api-project:python-app

git clone https://github.com/Sree49/Helm.git

for local check run image and check- docker run -p 9001:9001 python-app


Modify Helm chart details:

replicacount to 2

image repository change

servicetype: nodeport

helm install releasename foldername

helm install pythonapp python-app

kubectl get pods

kubectl get svc

kubectl get nodes -o wide

http://<external-node-ip>:port/hello

open port from node instances security group.

App:

<img src="./images/helm.png" alt="helm" width="400">

<img src="./images/eks.png" alt="eks" width="400">

<img src="./images/app.png" alt="app" width="400">


Helm File:

You can bundle several Helm Charts into a Single Helmfile to manage your kubernetes eco system. 

Helmfile helps you to keep isolation between the different environments(developemnt, staging, production)

It can help you to identify the differences between the new changes which you want to apply against the existing running deployment inside kubernetes cluster.

Install HelmFile:

wget https://github.com/roboll/helmfile/releases/download/v0.144.0/helmfile_linux_amd64

mv helmfile_linux_amd64 helmfile

chmod 777 helmfile 

sudo mv helmfile /usr/local/bin

helmfile --version

install: \
vi helmfile.yaml

--- \
releases:

  - name: releasename\
    chart: ./foldername \
    installed: true

helmfile sync

uninstall:\
vi helmfile.yaml:

--- \
releases:

  - name: releasename\
    chart: ./foldername \
    installed: false

helmfile sync

install helm chart on github repository

install helm-git plugin:

helm plugin install https://github.com/aslafy-z/helm-git.git

--- \
repositories: \
  - name: Helm \
    url: git+https://github.com/rahulwagh/helmchart@helloworld?ref=master&sparse=0

releases:

  - name: helloworld \
    chart: helloworld/helloworld \
    installed: false

helmfile sync

multiple helm chart:

---  \
releases:

  - name: helloworld1  \
    chart: ./helloworld1 \
    installed: true

  - name: helloworld2 \
    chart: ./helloworld2 \
    installed: true







