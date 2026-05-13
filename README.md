# Lab M4.03 - Remote State & Backends

## 📌 Overview
This project implements a production-standard architecture for **Terraform Remote State Management**. By migrating the state file from a local machine to the cloud, it solves the issues of state synchronization and concurrent modification conflicts in team collaboration.

## 🏗 Infrastructure
The following AWS infrastructure was built to manage the Terraform "memory":

* **State Bucket:** `guangzheng-li-terraform-state-bucket ` 
    * **Purpose**: Persistently store the `terraform.tfstate` file.
    * **Features**: **Versioning** enabled for disaster recovery; **Server-Side Encryption** (AES256) enabled to protect sensitive data.
* **Lock Table:** `terraform-state-locks`
    * **Purpose**: DynamoDB-based state locking mechanism.
    * **Features**: Uses `LockID` as the primary key to ensure only one process can modify infrastructure at a time.

## ⚙️ Backend Configuration
The `main-project` connects to the remote backend using the following configuration:

```hcl
terraform {
  # Configure the S3 backend for remote state storage
  backend "s3" {
    bucket         = "guangzheng-li-terraform-state-bucket " 
    key            = "main-project/terraform.tfstate" # Path to the state file within the bucket
    region         = "us-east-1"
    encrypt        = true # Enable server-side encryption
    dynamodb_table = "terraform-state-locks" # DynamoDB table used for state locking
  }
}