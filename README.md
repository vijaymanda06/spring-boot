# Spring Boot Application CI/CD Setup Guide

This guide provides step-by-step instructions for setting up a complete CI/CD pipeline for a Spring Boot application using modern DevOps tools and practices.

## Prerequisites

1. AWS Account with appropriate permissions
2. Git installed locally
3. Docker installed locally
4. kubectl CLI tool
5. helm CLI tool
6. AWS CLI configured

## Step 1: Local Development Setup

### Install Required Tools

```bash
# Install Java 17
winget install Microsoft.OpenJDK.17

# Install Docker Desktop
winget install Docker.DockerDesktop

# Install AWS CLI
winget install Amazon.AWSCLI

# Install kubectl
choco install kubernetes-cli

# Install Helm
choco install kubernetes-helm
```

### Configure AWS CLI

```bash
aws configure
```

## Step 2: Infrastructure Setup

### Create EKS Cluster

```bash
# Create EKS cluster
aws eks create-cluster \
    --name spring-boot-cluster \
    --region us-west-2 \
    --kubernetes-version 1.27 \
    --node-type t3.medium \
    --nodes 2

# Configure kubectl
aws eks update-kubeconfig --name spring-boot-cluster --region us-west-2
```

## Step 3: Jenkins Setup

### Install Jenkins on EC2

```bash
# Launch EC2 instance
aws ec2 run-instances \
    --image-id ami-0c55b159cbfafe1f0 \
    --instance-type t2.medium \
    --key-name your-key-pair \
    --security-group-ids sg-xxxxxxxx

# Install Jenkins (SSH into EC2 instance)
sudo yum update -y
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
sudo yum install jenkins java-17-openjdk-devel -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

## Step 4: ArgoCD Setup

```bash
# Install ArgoCD in the cluster
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

## Step 5: Application Deployment

### Build and Push Docker Image

```bash
# Build Docker image
docker build -t spring-boot-app .

# Tag and push to registry
docker tag spring-boot-app:latest your-registry/spring-boot-app:latest
docker push your-registry/spring-boot-app:latest
```

### Deploy with Helm

```bash
# Deploy application
helm upgrade --install spring-boot-app ./helm \
    --namespace spring-boot \
    --create-namespace \
    --values ./helm/values.yaml
```

## Step 6: Configure CI/CD Pipeline

1. Create Jenkinsfile in the repository root
2. Configure Jenkins pipeline job
3. Set up webhook for automated builds
4. Configure ArgoCD application

## Monitoring and Maintenance

1. Access Spring Boot Actuator endpoints
2. Monitor application logs
3. Check Kubernetes dashboard
4. Review ArgoCD sync status

## Security Considerations

1. Use RBAC for Kubernetes access
2. Secure Jenkins instance
3. Implement network policies
4. Regular security updates

## Troubleshooting

1. Check application logs: `kubectl logs -n spring-boot <pod-name>`
2. Verify pod status: `kubectl get pods -n spring-boot`
3. Check ArgoCD sync status: `argocd app get spring-boot-app`
4. Review Jenkins build logs

## Additional Resources

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Jenkins Documentation](https://www.jenkins.io/doc/)