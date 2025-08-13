# Hello World ArgoCD Application

This repository contains configuration files to deploy a simple "Hello World" web application using ArgoCD and GitOps principles.

## 📋 Prerequisites

- Kubernetes cluster (local or cloud)
- ArgoCD installed on the cluster
- kubectl configured to access your cluster
- Git repository (GitHub, GitLab, etc.)

## 🚀 Quick Start

### 1. Fork and Clone

1. Fork this repository to your GitHub account
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/argo-app.git
   cd argo-app
   ```

### 2. Update Repository URL

Update the `repoURL` in the ArgoCD application files:

```bash
# Update the repo URL in both files
sed -i 's|https://github.com/your-username/argo-app|https://github.com/YOUR_USERNAME/argo-app|g' argocd/application.yaml
sed -i 's|https://github.com/your-username/argo-app|https://github.com/YOUR_USERNAME/argo-app|g' argocd/app-of-apps.yaml
```

### 3. Deploy with ArgoCD

#### Option A: Direct Application Deployment
```bash
kubectl apply -f argocd/application.yaml
```

#### Option B: App of Apps Pattern (Recommended)
```bash
kubectl apply -f argocd/app-of-apps.yaml
```

### 4. Access the Application

#### Check deployment status:
```bash
# Check ArgoCD application status
kubectl get applications -n argocd

# Check pods
kubectl get pods -n hello-world

# Check services
kubectl get svc -n hello-world
```

#### Access the application:

**Option 1: Port Forward**
```bash
kubectl port-forward -n hello-world svc/hello-world-service 8080:8081
```
Then visit: http://localhost:8080

**Option 2: Ingress (if ingress controller is installed)**
```bash
# Add to /etc/hosts
echo "127.0.0.1 hello-world.local" | sudo tee -a /etc/hosts

# If using minikube
minikube tunnel
```
Then visit: http://hello-world.local

## 📁 Project Structure

```
argo-app/
├── manifests/           # Kubernetes manifests
│   ├── namespace.yaml   # Namespace definition
│   ├── deployment.yaml  # Application deployment
│   ├── service.yaml     # Service definition
│   └── ingress.yaml     # Ingress configuration
├── argocd/             # ArgoCD configurations
│   ├── application.yaml # ArgoCD Application
│   └── app-of-apps.yaml # App of Apps pattern
└── README.md           # This file
```

## 🔧 Configuration Details

### Application Components

- **Namespace**: `hello-world` - Isolated namespace for the application
- **Deployment**: 2 replicas of `maulik887/hello-world` container running on port 8080
- **Service**: ClusterIP service exposing port 8081 (maps to container port 8080)
- **Ingress**: Optional ingress for external access via port 8081

### ArgoCD Configuration

- **Auto-sync**: Enabled with pruning and self-healing
- **Sync Policy**: Automatic deployment on git changes
- **Health Checks**: Built-in Kubernetes resource health monitoring
- **Namespace Creation**: Automatic namespace creation if it doesn't exist

## 🔄 GitOps Workflow

1. Make changes to manifests in the `manifests/` directory
2. Commit and push changes to your git repository
3. ArgoCD automatically detects changes and syncs the application
4. Monitor deployment status in ArgoCD UI or via kubectl

## 🛠️ Customization

### Updating the Application

1. Modify files in the `manifests/` directory
2. Commit and push changes:
   ```bash
   git add .
   git commit -m "Update application configuration"
   git push origin main
   ```
3. ArgoCD will automatically deploy the changes

### Scaling the Application

Edit `manifests/deployment.yaml` and change the `replicas` field:
```yaml
spec:
  replicas: 5  # Scale to 5 replicas
```

### Updating the Container Image

To use a different container image, edit `manifests/deployment.yaml` and change the `image` field:
```yaml
spec:
  template:
    spec:
      containers:
      - name: hello-world
        image: your-username/your-image:tag  # Update this
```

## 🔍 Troubleshooting

### Check ArgoCD Application Status
```bash
kubectl describe application hello-world-app -n argocd
```

### View Application Logs
```bash
kubectl logs -l app=hello-world -n hello-world
```

### Force Sync (if auto-sync is disabled)
```bash
# Using ArgoCD CLI
argocd app sync hello-world-app

# Or via kubectl
kubectl patch application hello-world-app -n argocd --type merge -p='{"operation":{"initiatedBy":{"username":"admin"},"sync":{"revision":"HEAD"}}}'
```

### Common Issues

1. **Repository Access**: Ensure ArgoCD has access to your git repository
2. **RBAC**: Verify ArgoCD has proper permissions to create resources
3. **Resource Limits**: Check if cluster has sufficient resources
4. **Network Policies**: Ensure network policies don't block traffic

## 📚 Learn More

- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [GitOps Principles](https://www.gitops.tech/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test the deployment
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).