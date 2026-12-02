# Zay E-Commerce — Full-Stack DevOps Project

A learning/demo e-commerce application with a browser frontend, Node.js/Express API, MySQL database, Docker, Jenkins CI/CD, and Kubernetes.

## Technology stack
- Frontend: HTML, CSS, JavaScript
- Backend: Node.js, Express
- Database: MySQL 8
- DevOps: GitHub, Docker, Jenkins, Kubernetes

## Project structure
```text
zay-ecommerce-cicd/
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── nginx.conf
│   └── Dockerfile
├── backend/
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
├── database/
│   └── init.sql
├── k8s/
│   ├── namespace.yaml
│   ├── secret.yaml
│   ├── mysql.yaml
│   ├── backend.yaml
│   └── frontend.yaml
├── docker-compose.yml
└── Jenkinsfile
```

## 1. Run locally with Docker Compose
Install Docker and Docker Compose, then run these commands from the project root:

```bash
docker compose up --build -d
docker compose ps
```

Open:
- Website: http://localhost
- API health: http://localhost/api/health

To view logs:
```bash
docker compose logs -f
```

To stop:
```bash
docker compose down
```

To remove the demo database volume too:
```bash
docker compose down -v
```

## 2. Push the project to GitHub
Create an empty GitHub repository named `zay-ecommerce-cicd`, then:

```bash
git init
git add .
git commit -m "Build Zay E-Commerce full-stack application"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/zay-ecommerce-cicd.git
git push -u origin main
```

Replace `YOUR_GITHUB_USERNAME` with your GitHub username.

## 3. Jenkins CI/CD setup
Create a Jenkins Pipeline job and configure it to use this repository's `Jenkinsfile`.

Add these Jenkins credentials:
1. `dockerhub-creds` — Username with password/token for Docker Hub.
2. `kubeconfig` — Secret file containing a kubeconfig that can access your Kubernetes cluster.

Update the `DOCKERHUB_USER` environment value in the Jenkinsfile to your Docker Hub username. Ensure the Jenkins agent has Git, Docker CLI/daemon access, `kubectl`, and permission to use the supplied kubeconfig.

The pipeline checks out the repository, builds and pushes frontend/backend images, applies Kubernetes manifests, and updates the deployments.

## 4. Kubernetes deployment
The Jenkins pipeline deploys to the currently selected cluster in the supplied kubeconfig. For a manual deployment, first edit `k8s/secret.yaml` and replace the demo passwords. Then run:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/mysql.yaml
kubectl apply -f k8s/backend.yaml
kubectl apply -f k8s/frontend.yaml
kubectl get pods -n zay-ecommerce
kubectl get svc -n zay-ecommerce
```

The frontend service is NodePort 30080. If your cluster supports NodePort access, open `http://NODE_IP:30080`. In a local cluster, use port-forward:

```bash
kubectl port-forward -n zay-ecommerce svc/zay-frontend 8080:80
```
Then open http://localhost:8080.

## Important notes
- This is a portfolio/learning demo, not a production commerce platform.
- Checkout creates a demo order record; it does not process real payments.
- Change all sample passwords and use Kubernetes Secrets or a secret manager before sharing/deploying publicly.
- For production, add authentication, input validation, HTTPS, payment-provider integration, backups, monitoring, and stronger secret handling.
- Kubernetes manifests use a `ReadWriteOnce` PVC with the cluster's default StorageClass. A suitable StorageClass must exist.
