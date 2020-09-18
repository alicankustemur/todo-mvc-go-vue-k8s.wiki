We need a Service Account for using all infrastructure operations.

```bash
gcloud iam service-accounts create infra-admin --display-name infra-admin
```
then bind some roles to the Service Account.

- **Service Account Admin**
  - Create and manage service accounts. 
    - We will create two Service Accounts named **terraform** and **gke**. **terraform** named will do Terraform operations. **gke** named will be used for GKE cluster resource. 


- **Project IAM Admin**
  - Provides permissions to administer Cloud IAM policies on projects.
    - We will bind some policies to the created Service Accounts to limit these Service Accounts.

- **Service Account Key Admin**
  - Create and manage (and rotate) service account keys.
    - We need Service Account credentials to use it CI/CD pipelines.

- **Storage Admin**
  - Grants full control of objects and buckets.
    - We need create one bucket and upload some files the bucket for Terraform state management.

- **Kubernetes Engine Admin**
  - Provides access to full management of clusters and their Kubernetes API objects.
    - We need deploy applications with Helm to GKE Cluster.

```bash
gcloud projects add-iam-policy-binding todolist-app-1 \
  --member serviceAccount:infra-admin@todolist-app-1.iam.gserviceaccount.com \
  --role roles/iam.serviceAccountAdmin

gcloud projects add-iam-policy-binding todolist-app-1 \
  --member serviceAccount:infra-admin@todolist-app-1.iam.gserviceaccount.com \
  --role roles/resourcemanager.projectIamAdmin

gcloud projects add-iam-policy-binding todolist-app-1 \
  --member serviceAccount:infra-admin@todolist-app-1.iam.gserviceaccount.com \
  --role roles/iam.serviceAccountKeyAdmin

gcloud projects add-iam-policy-binding todolist-app-1 \
  --member serviceAccount:infra-admin@todolist-app-1.iam.gserviceaccount.com \
  --role roles/storage.admin

  gcloud projects add-iam-policy-binding todolist-app-1 \
  --member serviceAccount:infra-admin@todolist-app-1.iam.gserviceaccount.com \
  --role roles/container.admin

```

The Service Account creation completed.
Let's create a credential of the Service Account.

```bash
gcloud iam service-accounts keys create infra-admin-sa-credential.json \
    --iam-account=infra-admin@todolist-app-1.iam.gserviceaccount.com

created key [d70e558bbbfd127aedbbcca6042276d8d29729af] of type [json] as [infra-admin-sa-credential.json] for [infra-admin@todolist-app-1.iam.gserviceaccount.com]
````
Now, We need encrypt `infra-admin-sa-credential.json` file with **base64**.

```bash
cat infra-admin-sa-credential.json | base64                                           
ewogICJ0eXBlIjogInNlcnZpY2VfYWNjb3VudCIsCiAgInByb2plY3RfaWQiOiAidG9kb2xpc3QtdGVzdC0xIiwKICAicHJpdmF0ZV9...
```
then copy the value and navigate following order on Gitlab

```
Your Groups 
  -> TodoListApplication 
    -> Settings 
      -> CI/CD 
        -> Variables 
          -> Expand 
            -> Add Variable
```
Enter `INFRA_ADMIN_CREDENTIALS` value to **Key** and paste copied value to **Value** input then check **Protect variable** and **Mask variable** flags.