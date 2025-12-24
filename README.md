🚀 Flask + MySQL Application on Amazon EKS (Hands-On Project)
📌 Project Overview

<img width="270" height="250" alt="login-1" src="https://github.com/user-attachments/assets/3eef7f10-b1b8-4cf8-8d9d-1015704a878f" />
<img width="250" height="250" alt="successfully-2" src="https://github.com/user-attachments/assets/01a1af4e-cb8e-4a04-84e9-5a15eb5336d0" />
<img width="270" height="250" alt="invalid" src="https://github.com/user-attachments/assets/8c5738cb-93cf-43ef-852f-b93d5c7c17c9" />

This project demonstrates a real-world cloud-native deployment of a Flask web application with a MySQL backend on Amazon EKS (Elastic Kubernetes Service).
The goal of this project was not just to deploy an application, but to build, debug, validate, and understand an end-to-end Kubernetes-based system, exactly how it behaves in a production-like environment.

🏗️ Architecture
Browser
   |
AWS Elastic Load Balancer (Service: LoadBalancer)
   |
Kubernetes Service (ClusterIP)
   |
Flask Pods (Application Tier)
   |
MySQL Service (ClusterIP)
   |
MySQL Pod + Persistent Volume

🛠️ Tech Stack Used
AWS EKS | Docker | Amazon ECR | Kubernetes | Flask (Python) | MySQL | AWS Elastic Load Balancer | Linux & kubectl | YAML (Kubernetes manifests)

📂 Project Structure
flask-mysql-project/
│
├── app.py                  # Flask application (login logic)
├── Dockerfile              # Docker image build instructions
├── requirements.txt        # Python dependencies
├── init.sql                # MySQL database & table initialization
│
├── templates/
│   └── login.html          # Login UI
│
└── k8s/
    ├── mysql-deployment.yml
    ├── mysql-service.yml
    ├── flask-deployment.yml
    └── flask-service.yml

⚙️ Application Functionality
Displays a login page
Accepts username and password
Validates credentials against MySQL database
Shows login success or failure message
Demonstrates live database interaction from Kubernetes pods

🐳 Docker & Image Management (Hands-On)
Build Docker Image
>docker build -t sheetalkadolkar/flask-app .
Tag Image and push  for Amazon ECR
>docker tag sheetalkadolkar/flask-app:latest 659571592539.dkr.ecr.us-east-1.amazonaws.com/flask-app:latest
>docker push 659571592539.dkr.ecr.us-east-1.amazonaws.com/flask-app:latest

☸️ Kubernetes Deployment (Real Execution Order)
1️⃣ Create EKS Cluster
eksctl create cluster --name flask-mysql-eks --region us-east-1 --nodegroup-name ng-1 --node-type t3.small --nodes 2
2️⃣ Create ConfigMap for MySQL Initialization
kubectl create configmap mysql-initdb --from-file=init.sql
Verify:
kubectl get configmap mysql-initdb
3️⃣ Deploy MySQL (Database Tier)
kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/mysql-service.yml
4️⃣ Deploy Flask Application (App Tier)
kubectl apply -f k8s/flask-deployment.yml
kubectl apply -f k8s/flask-service.yml
🌐 Access the Application
kubectl get svc flask-service
Open in browser: http://aa422c7b95990487f919561320c94678-1681761997.us-east-1.elb.amazonaws.com

🧪 Verification & Debugging Commands Used
kubectl get pods
kubectl get svc
kubectl logs <pod-name>
kubectl describe pod <pod-name>
kubectl exec -it <mysql-pod> -- mysql -u root -p
kubectl delete pod <pod-name>

🧠 Key Problems Faced & Solved (Real Learning)
✔ ImagePullBackOff due to incorrect ECR image tags
✔ Understanding pod restarts and controller behavior
✔ MySQL init.sql not executing due to persistent volumes
✔ Old data persisting after redeployment (PVC lifecycle)
✔ kubectl context misconfiguration (localhost:8080 issue)
✔ Browser caching vs AWS ELB behavior
✔ End-to-end request → database → response validation

🎯 What I Learned (Most Important)
How EKS networking actually works
Difference between Pod IP, Service IP, and LoadBalancer
Why deleting pods does NOT delete database data
How Persistent Volumes and PVCs behave
How to debug real production-like Kubernetes issues
Why init.sql executes only on fresh volumes
How to validate full request → DB → response flow
How cloud-native applications are built, not just deployed

🧩 Key Takeaway
Seeing a login request submitted from the UI and validated inside MySQL running on Kubernetes proves that the entire system works — not just one layer.
This project strengthened my DevOps and Cloud-Native engineering mindset through real hands-on troubleshooting and validation.
