### State

[for more informations](https://www.terraform.io/docs/state/index.html)

Keeping state files on cloud bucket is best practices for their management.

> `backend.tf`

```terraform
terraform {
  backend "gcs" {
  }
}
```

First initializing starts `backend.tf`, it download state from **todolist-app-1-tf-state** bucket and check resource states. Then upload changing resources to the bucket.

### Providers

Let's add following providers, because we will work on Google Cloud Platform.

> `providers.tf`

```terraform
provider "google" {
  project     = var.project
  region      = var.region 
  version     = "~> 3.23.0"
}

provider "google-beta" {
  project     = var.project
  region      = var.region 
  version     = "~> 3.23.0"
}

provider "null" {
  version = "~> 2.1.2"
}

provider "local" {
  version = "~> 1.4.0"
}
```

`null` provider needed for resources named [`null_resource`](https://www.terraform.io/docs/providers/null/resource.html).

[`local`](https://www.terraform.io/docs/providers/local/index.html) provider is used manage local resources, such as files. We will create a  `xxxx-sa-credential.json` using it.


### Resources


First, We need enable necessary APIs & Services.

> `a part of variable.tf`

```terraform
variable "services" {
    description = "Terraform needs to be authorized to communicate with following the Google Cloud APIs"
    type        = list(string)
    
    default = [
        "container.googleapis.com",
        "compute.googleapis.com",
        "servicenetworking.googleapis.com",
        "cloudresourcemanager.googleapis.com",
    ]
}
```

Terraform enables a `google_project_service` resource until number of `var.services` . 

`disable_on_destroy  = false`

Do not disable the service on destroy. On destroy, we are going to destroy the project, but we need the APIs available to destroy the underlying resources.

> `services.tf`

```terraform
resource "google_project_service" "enabled_services" {
    project = var.project
    count   = length(var.services)
    service = element(var.services, count.index)
    
    disable_on_destroy  = false
}
```

Then enabling APIs & Services, We need a [VPC (Virtual Private Network)](https://cloud.google.com/vpc) and a [Subnet](https://cloud.google.com/vpc/docs/vpc#subnets_vs_subnetworks) resources.

```terraform
depends_on = [
    google_project_service.enabled_services
  ]
``` 

The interdependent resources must be created after a dependent resources.
`vpc` resource waits for `enabled_services` resource creation.

[for more informations Terraform Resource Dependencies](https://www.terraform.io/docs/configuration/resources.html#resource-dependencies)


> `vpc.tf`

```terraform
resource "google_compute_network" "vpc" {
  depends_on = [
    google_project_service.enabled_services
  ]

  name                    = "${var.project}-vpc"
  auto_create_subnetworks = "false"
}

resource "google_compute_subnetwork" "subnet" {
  name          = "${var.project}-subnet"
  region        = var.region
  network       = google_compute_network.vpc.name
  ip_cidr_range = var.ip_cidr_range

}
```

The `var.ip_cidr_range` is `10.10.0.0/24` and it comes from `terraform.tfvars`.
Subnet resource is created with `10.10.0.0/24` CIDR range.

We need create a dedicated GKE service account for the application cluster.

> `a part of variable.tf`

```terraform
variable "gke_service_account_roles" {
    description = "List of roles to be granted to the GKE cluster."
    type        = list(string)
    
    default = [
        "roles/editor",
        "roles/storage.objectViewer"
    ]
}
```

The service account is created, binded above roles then the Service Account key is created.

1. `roles/editor`
    - It role only can change existing resources

2. `roles/storage.objectViewer`
    - It role can pull GCR images.


> `service_account.tf`

```terraform

resource "google_service_account" "gke" {
    account_id   = "${var.project}-gke"
    display_name = "${var.project}-gke"
    project      = var.project
}

resource "google_service_account_key" "gke" {
    service_account_id = google_service_account.gke.name
    public_key_type    = "TYPE_X509_PEM_FILE"
}

resource "google_project_iam_member" "gke" {
    count   = length(var.gke_service_account_roles)
    project = var.project
    role    = element(var.gke_service_account_roles, count.index)
    member  = format("serviceAccount:%s", google_service_account.gke.email)
}
```

`google_container_cluster` is a GKE cluster resource.

It has 1 `initial_node_count` and node pool `node_count`.

We can't create a cluster with no node pool defined, but we want to only use
separately managed node pools. So we create the smallest possible default
node pool and immediately delete it. We set `remove_default_node_pool = true`  because of this.

```
min_master_version = data.google_container_engine_versions.gke_version.latest_master_version
```
`min_master_version` uses above data source. 
`data.google_container_engine_versions.gke_version.latest_master_version` comes from `versions.tf`

It pulls latest GKE version from specified region.

then bind what we have created VPC and Subnet resources before.

`master_auth` variables are empty, it means basic authentication is false. 

```json
client_certificate_config {
      issue_client_certificate = false
    }
```

then turn off certificate authorization with `issue_client_certificate = false`


`google_container_node_pool` is a Node Pool resource.

A node pool is a group of nodes within a cluster that all have the same configuration. All nodes have `n1-standard-1` machine type.

We bind the Service Account named `gke` we created before.


> `gke.tf`

```terraform
resource "google_container_cluster" "primary" {
  name     = "gke"
  location = var.region

  remove_default_node_pool = true
  initial_node_count       = var.initial_node_count

  min_master_version = data.google_container_engine_versions.gke_version.latest_master_version

  network     = google_compute_network.vpc.name
  subnetwork  = google_compute_subnetwork.subnet.name

  master_auth {
    username = ""
    password = ""

    client_certificate_config {
      issue_client_certificate = false
    }
  }
}

resource "google_container_node_pool" "primary_nodes" {
  name       = "${google_container_cluster.primary.name}-node-pool"
  location   = var.region
  cluster    = google_container_cluster.primary.name
  node_count = var.node_count

  node_config {
    service_account = google_service_account.gke.email

    oauth_scopes = [
      "https://www.googleapis.com/auth/logging.write",
      "https://www.googleapis.com/auth/monitoring",
    ]

    labels = {
      env = var.project
    }

    machine_type = var.machine_type
    tags         = ["gke-node", "${var.project}-gke"]
    metadata = {
      disable-legacy-endpoints = "true"
    }
  }
}
```

> `a part of version.tf`

```terraform
data "google_container_engine_versions" "gke_version" {
  depends_on = [google_project_service.enabled_services]

  project  = var.project
  location = var.region
}
```

The **External IPs** will use for **Kubernetes Service Load Balancer** types.


> `external_ip.tf`

```terraform
resource "google_compute_address" "back_end" {
    name = "back-end"
}

resource "google_compute_address" "front_end" {
    name = "front-end"
}
```

`get_credentials` resource makes `gcloud auth` and `KUBECONFIG`.

It runs on GitLab `terraform` jobs container's local terminal.

The following stuff is a trick for always run.
```json
triggers = {
        always_run = "${timestamp()}"
    }
````

`service_account_key_json` resource creates a credential json for created the **Service Account** named `gke`.

`enable_pull_gcr_images` resource creates a [**Kubernetes Secret Object**](https://kubernetes.io/docs/concepts/configuration/secret/) typed `kubernetes.io/dockerconfigjson` then patch `default` [**Kubernetes Service Account**](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/).


> `null_resource.tf`

```terraform
resource "null_resource" "get_credentials" {
    depends_on = [google_container_cluster.primary]

    triggers = {
        always_run = "${timestamp()}"
    }

    provisioner "local-exec" {
        command = <<EOT
            gcloud auth activate-service-account --key-file="$GOOGLE_APPLICATION_CREDENTIALS" --project=${var.project}
            gcloud config set core/project ${var.project} 
            gcloud config set compute/region ${var.region}
            gcloud config set compute/region ${var.region}
            gcloud container clusters get-credentials ${google_container_cluster.primary.name} --region ${var.region}
        EOT
    }
}

resource "local_file" "service_account_key_json" {
    content  = base64decode(google_service_account_key.gke.private_key)
    filename = "${path.module}/${google_service_account.gke.account_id}.json"
}

resource "null_resource" "enable_pull_gcr_images" {
    depends_on = [null_resource.get_credentials]
    
    triggers = {
        always_run = "${timestamp()}"
    }

    provisioner "local-exec" {
        command = <<EOT
            kubectl create secret docker-registry ${google_service_account.gke.account_id} \
                --docker-server=https://eu.gcr.io \
                --docker-username=_json_key \
                --docker-email=user@example.com \
                --docker-password="$(cat ${path.module}/${google_service_account.gke.account_id}.json )"
            
            kubectl patch serviceaccount default \
                -p "{\"imagePullSecrets\": [{\"name\": \"${google_service_account.gke.account_id}\"}]}"
        EOT
    }
}
```

In variable definitions (`.tfvars`) files, either specified on the command line or automatically loaded.

> `terraform.tfvars`

```terraform
machine_type= "n1-standard-1"
ip_cidr_range = "10.10.0.0/24"
initial_node_count = 1
node_count = 1
```

To constrain the provider version as suggested, add a **required_providers** block inside a terraform block.
so the version will be enforce to use.

> `a part of version.tf`

```terraform
terraform {
  required_version = ">= 0.12"
}
```

It gives defined outputs.

> `outputs.tf`

```terraform
output "cluster_name" {
    value = google_container_cluster.primary.name
}

output "back_end_external_ip" {
    value = google_compute_address.back_end.address
}

output "front_end_external_ip" {
    value = google_compute_address.front_end.address
}
```

- If the `1-apply` job runs succeeded gives three outputs.

```
Outputs:
backend_external_ip = 34.65.248.48
cluster_name = gke
frontend_external_ip = 34.65.182.235
```

then copy the output values `backend_external_ip`, `frontend_external_ip`   and navigate following order on Gitlab

```
Your Groups 
  -> TodoListApplication 
    -> Settings 
      -> CI/CD 
        -> Variables 
          -> Expand 
            -> Add Variable
```

Enter `BACKEND_EXTERNAL_IP` value to **Key** and paste copied value to **Value** input then uncheck **Protect variable** and **Mask variable** flags.

Enter `FRONTEND_EXTERNAL_IP` value to **Key** and paste copied value to **Value** input then uncheck **Protect variable** and **Mask variable** flags.
