First, go to;

```
Your Groups 
  -> TodoListApplication 
    -> Settings 
      -> CI/CD 
        -> Variables 
          -> Expand 
            -> Add Variable
```
Enter `REGION` value to **Key** and paste `europe-west6` value to **Value** input then uncheck **Protect variable** and **Mask variable** flags.

> europre-west6 (Zurich, Switzerland) is a fairly close region and it has low latency.

This repo has a pipeline. **(.gitlab-ci.yml)** 

The pipeline has two stages.

1. **prerequisites**
  - `0-create_terraform_service_account_credentials`
  - `1-create_tf_state_bucket`

2. **terraform**
  - `0-plan`
  - `1-apply`
  - `2-destroy`

#### Pipeline

It has only one docker image named `alicankustemur/gcloud-terraform`.
The docker image contains `gcloud-sdk`, `terraform`, `kubectl` and `helm` binaries.
The docker image is managed from [infrastructure/create-gcloud-terraform-docker-image](https://gitlab.com/todo-list-application/infrastructure/create-gcloud-terraform-docker-image) repository.

`.prerequisites_before_script_template` only runs on `prerequisites` stage.
It creates a infra-admin-sa-credential.json file using `INFRA_ADMIN_CREDENTIALS` variable then authenticate to gcloud and the project with this infra-admin-sa-credential.json.

`.terraform_before_script_template` only runs on `terraform` stage.
It creates a terraform-sa-credential.json file using `TERRAFORM_CREDENTIALS` variable then set `GOOGLE_APPLICATION_CREDENTIALS` variable with this terraform-sa-credential.json.

#### Create Service Account

- Go to CI/CD -> Pipelines, select `prerequisites` stage and run `0-create_terraform_service_account_credentials` job.

This will:

1. Create a Service Account **terraform**
2. Bind many roles to the Service Account [(Role List)](#role-list)
3. Create a credential key of the Service Account
4. Show the credential key as base64 encrypted

then copy the output value and navigate following order on Gitlab

```
Your Groups 
  -> TodoListApplication 
    -> Settings 
      -> CI/CD 
        -> Variables 
          -> Expand 
            -> Add Variable
```
Enter `TERRAFORM_CREDENTIALS` value to **Key** and paste copied value to **Value** input then check **Protect variable** and **Mask variable** flags.


#### Role List

| Role                            | Title                     | Description                                                                                                                       | Why                                                                                                                                                                |
|---------------------------------|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| container.admin                 | Kubernetes Engine Admin   | Provides access to full management of clusters and their Kubernetes API objects.                                                  | Because We want create a GKE cluster :)                                                                                                                            |
| compute.admin                   | Compute Admin             | Full control of all Compute Engine resources.                                                                                     | GKE Clusters are created on Virtual Machines.                                                                                                                      |
| iam.serviceAccountAdmin         | Service Account Admin     | GKE Clusters are created on Virtual Machines.                                                                                     | GKE will use a Service Account. For create this one.                                                                                                               |
| iam.serviceAccountUser          | Service Account User      | Run operations as the service account.                                                                                            | If the user will be managing virtual machine instances that are configured to run as a service account, you must also grant the roles/iam.serviceAccountUser role. |
| resourcemanager.projectIamAdmin | Project IAM Admin         | Provides permissions to administer Cloud IAM policies on projects.                                                                | We only want to perform Project IAM operations.                                                                                                                    |
| serviceusage.serviceUsageAdmin  | Service Usage Admin       | Ability to enable, disable, and inspect service states, inspect operations, and consume quota and billing for a consumer project. | Enable needed APIs and services.                                                                                                                                   |
| storage.objectAdmin             | Storage Object Admin      | Grants full control of objects, including listing, creating, viewing, and deleting objects.                                       | Manage Terraform state files on Bucket.                                                                                                                            |
| iam.serviceAccountKeyAdmin      | Service Account Key Admin | Create and manage (and rotate) service account keys.                                                                              | Create a credential of Service Account **terraform** named.                                                                                                        |
| compute.publicIpAdmin           | Compute Public IP Admin   | Full control of public IP address management for Compute Engine.                                                                  | We want create two External IP for load balancers.                                                                                                                 |
| compute.securityAdmin           | Compute Security Admin    | Permissions to create, modify, and delete firewall rules and SSL certificates, and also to configure Shielded VMBETA settings.    | We need it some permissions when we create External IP.                                                                                                            |

#### Create a Storage Bucket for Terraform State Files

To work on our infrastructure with a team, we can use source control to share our infrastructure code. By default, Terraform stores the state of our infrastructure in a local state file. We could commit it with our infrastructure code, but the best practice for sharing a Terraform state when working with teams is to store it in remote storage. In our case, we will configure Terraform to store the state in a Google Cloud Storage Bucket.

![tfstate on Storage Bucket](images/tf-state.png)

- Go to this repo pipelines and `prerequisites` stage and run job `1-create_tf_state_bucket` named.

This will:

1. Create a Bucket named **todolist-app-1-tf-state** on the project.
2. Enable Bucket versioning.
3. Bind **legacyBucketWriter** IAM role to the bucket for **terraform** Service Account.

#### Terraform

**terraform** stages contains 3 jobs.

1. `0-plan` runs every time when **terraform** folder changes.
  
  - This job is information job, if it is failed, don't run `1-apply` job.

  - The [terraform plan](https://www.terraform.io/docs/commands/plan.html) command is used to create an execution plan. Terraform performs a refresh, unless explicitly disabled, and then determines what actions are necessary to achieve the desired state specified in the configuration files.

  - It download state from **todolist-app-1-tf-state** bucket and check resource states. If resources are not created, it shows: 
  ```
  Plan: 17 to add, 0 to change, 0 to destroy.
  ```
2. `1-apply` runs manual.
  
  - The [terraform apply](https://www.terraform.io/docs/commands/apply.html) command is used to apply the changes required to reach the desired state of the configuration, or the pre-determined set of actions generated by a terraform plan execution plan. We added `--auto-approve` to the apply command. The plan not works because of it.

  - It download state from **todolist-app-1-tf-state** bucket and check resource states. If resources are not created, it creates resources.

  - If you add a new Terraform `.tf` file or edit current files and run the job. It makes only new changes.


3. `2-destroy` runs manual.
  
  - The [terraform destroy](https://www.terraform.io/docs/commands/destroy.html) command is used to destroy the Terraform-managed infrastructure or the pre-determined set of actions generated by a terraform plan execution plan.
  We added `--auto-approve` to the apply command. The plan not works because of it.

  - It download state from **todolist-app-1-tf-state** bucket and check resource states. If resources are created, it removes all resources by created Terraform.

> terraform init command runs on every jobs, because every job is occurs independently of each other. It command has a `-backend-config="bucket=${BUCKET_NAME}"` flag. Because the backend values only have hard-coded, they can not variable. [open related issue](https://github.com/hashicorp/terraform/issues/13022)