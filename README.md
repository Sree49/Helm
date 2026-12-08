Helm:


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


