You'll need create a Google Cloud Project with billing enabled.

First, login to Google Cloud.
```
gcloud auth login

You are now logged in as [xxxx.xxxx@gmail.com].
Your current project is [None].  You can change this setting by running:
  ~ gcloud config set project PROJECT_ID
```

gcloud wants we set project id but we have not a project right now. 

Let's create one.

```bash
gcloud projects create todolist-app-1 --name="todolist-app-1"  

Create in progress for [https://cloudresourcemanager.googleapis.com/v1/projects/todolist-app-1].
Waiting for [operations/cp.5815597820078033491] to finish...done.
Enabling service [cloudapis.googleapis.com] on project [todolist-app-1]...
Operation "operations/acf.6284ecb8-f761-4c48-93ec-7c6e1546b5a4" finished successfully.
```
then set project id.

```bash
gcloud config set project todolist-app-1 
```

Well, Copy the project id value and navigate following order on Gitlab

```
Your Groups 
  -> TodoListApplication 
    -> Settings 
      -> CI/CD 
        -> Variables 
          -> Expand 
            -> Add Variable
```
Enter `PROJECT` value to **Key**  and `todolist-app-1` value to **Value** input then not check **Protect variable** and **Mask variable** flags.


We need enable some [Google Cloud APIs & Services.](https://cloud.google.com/apis)

- **Identity and Access Management (IAM) API**
  - Manages identity and access control for Google Cloud Platform resources, including the creation of service accounts, which you can use to authenticate to Google and make API calls.

- **Cloud Resource Manager API**
  - Creates, reads, and updates metadata for Google Cloud Platform resource containers.

- **Cloud Billing API**
  - Allows developers to manage billing for their Google Cloud Platform projects programmatically.

```bash
gcloud services enable iam.googleapis.com
gcloud services enable cloudresourcemanager.googleapis.com
gcloud services enable cloudbilling.googleapis.com
```
The project creation completed.

Let's install alpha component for enable billing.

```bash
gcloud components install alpha
```

then list billing accounts

```bash
gcloud alpha billing accounts list

ACCOUNT_ID            NAME                OPEN  MASTER_ACCOUNT_ID
0X0X0X-0X0X0X-0X0X0X  My Billing Account  True
```

and link the created project.

```bash
gcloud alpha billing projects link todolist-app-1 \                                               
      --billing-account 0X0X0X-0X0X0X-0X0X0X

billingAccountName: billingAccounts/0X0X0X-0X0X0X-0X0X0X
billingEnabled: true
name: projects/todolist-app-1/billingInfo
projectId: todolist-app-1
```