# 🧱 Task 3: Infrastructure as Code (IaC) with Terraform

## 🎯 Objective

Provision a local Docker container using Terraform.

---

## 🛠 Tools Used

- **Terraform** (v1.x)
- **Docker** (Engine running locally)
- **Terraform Docker Provider**

---

## 📁 Deliverables

- `main.tf` – Terraform code for provisioning
- ✅ Screenshots:
  - `terraform init`  
    ![terraform init](./assets/terraforminit.png)
  - `terraform plan`  
    ![terraform plan](./assets/terraformplan.png)
  - `terraform apply`  
    ![terraform apply](./assets/terraformapply.png)
  - Docker container running (`docker ps`)  
    ![docker ps](./assets/dockerps.png)
  - Access to `localhost:8080`  
    ![localhost access](./assets/localhost.png)
  - `terraform state`  
    ![terraform state](./assets/terraformdestroyed.png)
  - `terraform destroy`  
    ![docker running](./assets/docker.png)

---

## ⚙️ Setup Instructions

### 1. 🔧 Initialize Terraform

```bash
terraform init
