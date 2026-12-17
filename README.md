# Cloud Native Microservices System (E-Commerce Backend)

A distributed, cloud-native e-commerce backend built with **FastAPI**, **PostgreSQL**, **NGINX**, **Docker**, **Kubernetes (K3s)**, **Terraform**, and **GitHub Actions**.

Each business domain runs as an independent microservice communicating via REST APIs behind an NGINX API Gateway, with automated infrastructure provisioning and CI/CD pipelines.

## Table of Contents

* [Project Overview](#project-overview)
* [Architecture & Services](#architecture--services)
* [Tech Stack](#tech-stack)
* [Database Schema](#database-schema)
* [API Endpoints](#api-endpoints)
* [Local Deployment (Vagrant + K3s)](#local-deployment-vagrant--k3s)
* [Cloud Deployment (AWS + Terraform)](#cloud-deployment-aws--terraform)
* [CI/CD Pipeline (GitHub Actions)](#cicd-pipeline-github-actions)
* [Verification & Health Checks](#verification--health-checks)
* [Troubleshooting](#troubleshooting)

## Project Overview

Traditional monolithic applications become difficult to maintain and scale as they grow. This project demonstrates a **cloud-native microservices architecture** for an e-commerce platform, providing:

* **Modularity & Fault Isolation:** Separate services for users, products, and orders.
* **Containerization:** Portable Docker images for every microservice.
* **Orchestration:** Kubernetes (K3s) for service discovery, scaling, and self-healing.
* **Infrastructure as Code (IaC):** Terraform for automated AWS EC2 and security group provisioning.
* **CI/CD Automation:** GitHub Actions for building, pushing Docker images, and deploying updates on push to `main`.

## Architecture & Services

All external traffic enters through the **API Gateway (NGINX)** exposed on **NodePort `30008`**, which reverse-proxies requests to the internal `ClusterIP` services.

| Component | Kubernetes Service Type | Internal Port | External / NodePort | Role |
| :--- | :--- | :--- | :--- | :--- |
| `api-gateway` | `NodePort` | `80` | `30008` | NGINX reverse proxy and API gateway |
| `user-service` | `ClusterIP` | `8000` | — | User registration, login, and authentication |
| `product-service` | `ClusterIP` | `8000` | — | Product catalog and inventory management |
| `order-service` | `ClusterIP` | `8000` | — | Order creation, validation, and retrieval |
| `postgres` | `ClusterIP` | `5432` | — | Relational database for persistent storage |

## Tech Stack

| Technology | Purpose & Role |
| :--- | :--- |
| **Python** | Backend programming language |
| **FastAPI** | High-performance framework for building REST APIs & Swagger docs |
| **PostgreSQL** | Persistent relational database |
| **NGINX** | Reverse proxy and API gateway |
| **Docker** | Containerizes each microservice into portable images |
| **Kubernetes (K3s)** | Container orchestration, scaling, and automatic recovery |
| **Terraform** | Automates AWS infrastructure provisioning |
| **AWS (EC2)** | Hosts compute, networking, and cloud resources |
| **GitHub Actions** | Automates CI/CD build, image push, and deployment workflows |

## Database Schema

The system uses a relational PostgreSQL database with the following core entities:

| Table Name | Important Fields | Purpose |
| :--- | :--- | :--- |
| `USERS` | `user_id`, `name`, `email`, `password` | Stores customer account information |
| `PRODUCTS` | `product_id`, `name`, `price`, `stock` | Stores product catalog and inventory |
| `ORDERS` | `order_id`, `user_id`, `total_amount` | Stores customer order headers and status |
| `ORDER_ITEMS` | `order_item_id`, `order_id`, `product_id`, `quantity` | Links multiple products to each order |
| `ADMIN` | `admin_id`, `username`, `role` | Stores administrator details |
| `DEPLOYMENT_LOGS` | `log_id`, `service_name`, `status` | Tracks deployment and CI/CD activity logs |

### Key Relationships

* **USER** places **ORDER** (one-to-many)
* **ORDER** contains **ORDER_ITEM**
* **PRODUCT** includes **ORDER_ITEM**
* **ADMIN** manages **DEPLOYMENT_LOG**

## API Endpoints

Once deployed, interactive Swagger UI documentation is available through the API Gateway on port `30008`:

### 1. User Service (`/users/docs`)

* `GET /users/health` — Service health check
* `POST /users/register` — Register a new user
* `POST /users/login` — Authenticate user and obtain token
* `GET /users/users` — List registered users *(protected)*

*Validations:* Valid email format required; password cannot be empty.

### 2. Product Service (`/products/docs`)

* `GET /products/health` — Service health check
* `GET /products/` — List all available products
* `POST /products/` — Create a new product
* `GET /products/{product_id}` — Retrieve details for a specific product

*Validations:* Product price must be positive; stock quantity cannot be negative.

### 3. Order Service (`/orders/docs`)

* `GET /orders/health` — Service health check
* `GET /orders/` — List orders *(protected)*
* `POST /orders/` — Create a new order *(protected)*
* `GET /orders/{order_id}` — Retrieve a specific order *(protected)*

*Validations:* User must be authenticated; product must exist; quantity must be greater than zero.

## Local Deployment (Vagrant + K3s)

### Prerequisites

* [VirtualBox](https://www.virtualbox.org/)
* [Vagrant](https://www.vagrantup.com/)
* Git / Git Bash

### Step 1: Set Up the Vagrant VM

Create a directory for your VM and initialize a `Vagrantfile`:

```bash
mkdir -p vagrant-vms/ecommerce-k8s
cd vagrant-vms/ecommerce-k8s

cat << 'EOF' > Vagrantfile
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "ecommerce-k8s"

  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.network "forwarded_port", guest: 30008, host: 30008, auto_correct: true

  config.vm.provider "virtualbox" do |vb|
    vb.name = "ecommerce-k8s"
    vb.memory = "3072"
    vb.cpus = 2
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update -y
    apt-get install -y git curl ca-certificates
    curl -sfL https://get.k3s.io | sh -
    chmod 644 /etc/rancher/k3s/k3s.yaml
  SHELL
end
EOF
```

### Step 2: Boot and SSH into the VM

```bash
vagrant up
vagrant ssh
```

*(If your VM is already running without Kubernetes installed, install K3s inside the VM with:)*

```bash
curl -sfL https://get.k3s.io | sh -
sudo chmod 644 /etc/rancher/k3s/k3s.yaml
```

### Step 3: Clone the Repository & Apply Kubernetes Manifests

```bash
git clone https://github.com/maheshaneraye/ecommerce-microservices.git
cd ecommerce-microservices

# Apply Kubernetes manifests (replace k8s/ if your folder has a different name)
sudo kubectl apply -f k8s/
```

### Step 4: Access Swagger UI Locally

Replace `<VM_IP>` with your VM's private IP (e.g., `192.168.56.10`, check with `hostname -I`) or `localhost` if port forwarding is enabled:

* **User Service:** `http://<VM_IP>:30008/users/docs`
* **Product Service:** `http://<VM_IP>:30008/products/docs`
* **Order Service:** `http://<VM_IP>:30008/orders/docs`

## Cloud Deployment (AWS + Terraform)

The `infra/` directory contains Terraform configurations to provision an AWS EC2 instance (`t3.small`) and security group for Kubernetes.

### Prerequisites

* AWS account & configured AWS CLI (`aws configure`)
* [Terraform](https://www.terraform.io/downloads) installed locally
* SSH key pair (`ecommerce-microservices-key.pem`)

### Step 1: Provision AWS Infrastructure with Terraform

```bash
cd infra/
terraform init
terraform plan
terraform apply
```

After applying, Terraform outputs:

* `instance_public_ip` — Public IPv4 address of the EC2 instance
* `ssh_command` — Ready-to-use SSH command to connect to the server

### Step 2: SSH into the EC2 Instance

```bash
chmod 400 ecommerce-microservices-key.pem
ssh -i ecommerce-microservices-key.pem ubuntu@<EC2_PUBLIC_IP>
```

### Step 3: Install K3s (if not pre-installed)

```bash
sudo apt-get update -y
sudo apt-get install -y git curl ca-certificates
curl -sfL https://get.k3s.io | sh -
sudo chmod 644 /etc/rancher/k3s/k3s.yaml
```

### Step 4: Clone the Repository & Deploy to Kubernetes

```bash
git clone https://github.com/maheshaneraye/ecommerce-microservices.git
cd ecommerce-microservices

# Apply Kubernetes manifests (replace k8s/ if your folder has a different name)
sudo kubectl apply -f k8s/
```

### Step 5: Access Swagger UI on AWS

Ensure your AWS Security Group allows inbound TCP traffic on port **`30008`** (and port `22` for SSH), then open:

* **User Service:** `http://<EC2_PUBLIC_IP>:30008/users/docs`
* **Product Service:** `http://<EC2_PUBLIC_IP>:30008/products/docs`
* **Order Service:** `http://<EC2_PUBLIC_IP>:30008/orders/docs`

### Tear Down AWS Resources

When you are finished and want to stop billing:

```bash
cd infra/
terraform destroy
```

## CI/CD Pipeline (GitHub Actions)

On every push to the `main` branch, the GitHub Actions workflow automates:

1. Checking out the repository code
2. Logging in to Docker Hub
3. Building and pushing Docker images for:
   * `product-service`
   * `user-service`
   * `order-service`
4. Connecting to the remote server via SSH and deploying the updated containers

## Verification & Health Checks

Run these commands inside the VM or EC2 instance to verify the cluster:

```bash
# Check node readiness
kubectl get nodes

# Watch all pods until READY is 1/1 and STATUS is Running
kubectl get pods -w

# Verify services and NodePort mapping (expected: 80:30008/TCP on api-gateway)
kubectl get svc

# Test API Gateway health endpoints locally
curl -i http://127.0.0.1:30008/users/health
curl -i http://127.0.0.1:30008/products/health
curl -i http://127.0.0.1:30008/orders/health
```

## Troubleshooting

* **Pods restarting once during initial boot:** Normal if `user-service`, `product-service`, or `order-service` start before `postgres` finishes initializing. They will settle at `1/1 Running`.
* **Pod stuck in `ImagePullBackOff` or `ErrImagePull`:** Inspect the image name and pull errors with:
  ```bash
  kubectl describe pod <pod-name>
  ```
* **Cannot reach port `30008` from browser:**
  1. Confirm the VM IP with `hostname -I` (or EC2 public IP in AWS Console).
  2. Confirm `api-gateway` is mapped to `30008` with `kubectl get svc`.
  3. On AWS, verify inbound rule TCP `30008` is open in the instance's Security Group.
  4. Inspect NGINX gateway logs with `kubectl logs -l app=api-gateway`.
* **Checking service logs:**
  ```bash
  kubectl logs -f <pod-name>
  ```
