# Development Cluster Setup Guide

This guide will help you create a development EKS cluster using Terraform.

## What This Creates

- **EKS Cluster**: Kubernetes cluster optimized for development
- **Custom VPC**: Isolated network with public and private subnets
- **Worker Nodes**: 2 t3.small instances (cost-effective for dev)
- **Security Groups**: Properly configured for EKS
- **OIDC Provider**: For Kubernetes service accounts
- **Logging**: Enabled for debugging

## Prerequisites

### 1. Install Required Tools

```bash
# Install Terraform
# Windows: Download from https://terraform.io/downloads
# Mac: 
brew install terraform

# Linux:
sudo apt-get update && sudo apt-get install terraform

# Install AWS CLI
# Mac:
brew install awscli

# Linux:
sudo apt-get install awscli

# Install kubectl
# Mac:
brew install kubectl

# Linux:
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

### 2. Configure AWS Credentials

```bash
# Method 1: Using AWS CLI
aws configure
# Enter your Access Key ID
# Enter your Secret Access Key  
# Enter region: us-west-2
# Enter output format: json

# Method 2: Environment Variables
export AWS_ACCESS_KEY_ID="your-access-key-id"
export AWS_SECRET_ACCESS_KEY="your-secret-access-key"
export AWS_DEFAULT_REGION="us-west-2"
```

## Step-by-Step Deployment

### Step 1: Create Project Directory
```bash
mkdir dev-cluster-terraform
cd dev-cluster-terraform
```

### Step 2: Create Configuration Files

Create the following files in your directory:

1. **main.tf** - Copy the main configuration from the artifact above
2. **terraform.tfvars** - Copy the variables configuration
3. **versions.tf** - Copy the version constraints

### Step 3: Customize Your Configuration

Edit `terraform.tfvars` to match your preferences:

```hcl
aws_region         = "us-west-2"        # Change to your preferred region
cluster_name       = "my-dev-cluster"   # Change cluster name
project_name       = "my-project"       # Your project name
owner              = "your-name"        # Your name or team
node_instance_type = "t3.small"         # t3.micro for minimal costs
node_desired_size  = 2                  # Number of worker nodes
```

### Step 4: Deploy the Cluster

```bash
# Initialize Terraform
terraform init

# Review the deployment plan
terraform plan

# Deploy the cluster (takes 10-15 minutes)
terraform apply
# Type 'yes' when prompted
```

### Step 5: Configure kubectl

After deployment completes:

```bash
# Configure kubectl to use your new cluster
aws eks update-kubeconfig --region us-west-2 --name my-dev-cluster

# Verify the cluster is working
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
```

## Development Features

This dev cluster includes several features optimized for development:

### Cost Optimization
- **t3.small instances**: Balance of performance and cost
- **Single NAT Gateway**: Reduces costs compared to multi-AZ NAT
- **gp3 storage**: Better cost/performance than gp2
- **Spot instances**: Can be enabled for further cost savings

### Development-Friendly Features
- **Full logging enabled**: Helps with debugging
- **OIDC provider**: Enables service account integration
- **Proper tagging**: Easy to identify and manage resources
- **Security groups**: Configured for EKS requirements

### Networking
- **Custom VPC**: Isolated from other resources
- **Public/Private subnets**: Proper network segmentation
- **Internet Gateway**: For external access
- **Route tables**: Properly configured routing

## Common Development Tasks

### Installing Essential Tools

```bash
# Install Helm (package manager for Kubernetes)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Install AWS Load Balancer Controller
kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.12.0/cert-manager.yaml

# Install metrics server (for resource monitoring)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Useful kubectl Commands for Development

```bash
# Get all resources
kubectl get all -A

# Watch pods in real-time
kubectl get pods -A -w

# Describe a problematic pod
kubectl describe pod <pod-name> -n <namespace>

# Get logs from a pod
kubectl logs <pod-name> -n <namespace> -f

# Port forward to access applications locally
kubectl port-forward svc/<service-name> 8080:80 -n <namespace>

# Create a test pod
kubectl run test-pod --image=nginx --port=80

# Execute commands in a pod
kubectl exec -it <pod-name> -n <namespace> -- /bin/bash
```

## Cost Management

### Monitor Costs
- Use AWS Cost Explorer to track spending
- Set up billing alerts
- Review resources regularly

### Cost-Saving Tips
```bash
# Scale down nodes when not in use
kubectl scale deployment <deployment-name> --replicas=0

# Use node auto-scaling
# Already configured in the cluster

# Stop/start the cluster
terraform destroy  # Completely remove (saves most money)
terraform apply    # Recreate when needed
```

## Troubleshooting

### Common Issues

1. **Authentication errors**
   ```bash
   # Re-configure kubectl
   aws eks update-kubeconfig --region us-west-2 --name my-dev-cluster --profile default
   ```

2. **Nodes not joining cluster**
   ```bash
   # Check node group status
   aws eks describe-nodegroup --cluster-name my-dev-cluster --nodegroup-name my-dev-cluster-nodes
   ```

3. **Pod scheduling issues**
   ```bash
   # Check node resources
   kubectl describe nodes
   kubectl top nodes
   ```

### Getting Help
- Check AWS EKS logs in CloudWatch
- Use `kubectl describe` for resource details
- Check security group configurations
- Verify IAM roles and policies

## Cleanup

### Temporary Cleanup (Save Money)
```bash
# Scale down workloads
kubectl scale deployment --all --replicas=0 -A

# This keeps the cluster but stops most workloads
```

### Complete Cleanup
```bash
# Destroy everything (saves the most money)
terraform destroy
# Type 'yes' when prompted

# This will delete:
# - EKS cluster
# - Worker nodes  
# - VPC and networking
# - Security groups
# - IAM roles (cluster-specific ones)
```

## Next Steps

After your cluster is running:

1. **Install development tools** (Helm, monitoring, etc.)
2. **Deploy sample applications** 
3. **Set up CI/CD pipelines**
4. **Configure monitoring and logging**
5. **Practice Kubernetes operations**

## Support

If you encounter issues:
- Check the AWS EKS documentation
- Review Terraform AWS provider docs
- Use `terraform plan` to see what changes will be made
- Use `kubectl describe` to diagnose Kubernetes issues

---

**Remember**: This is a development cluster. For production, you'll need additional security, monitoring, and high-availability configurations.
