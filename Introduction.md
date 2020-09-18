This repo deploys **a GKE cluster** with **Terraform** and creates the prerequisites on **GitLab CI/CD**.

* First, **prerequisites** stage creates a [Service Account](https://cloud.google.com/iam/docs/understanding-service-accounts) named **terraform**, binds only needed IAM policies to the **Service Account** and a [Storage Bucket](https://cloud.google.com/storage/docs/json_api/v1/buckets) named **$PROJECT_ID-tf-state-bucket.**

* Then **terraform** stage plans, creates and destroys GKE cluster resources.