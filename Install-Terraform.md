To install Terraform, find the [appropriate package](https://www.terraform.io/downloads.html) for your system and download it as a zip archive.

for macOS : https://releases.hashicorp.com/terraform/0.12.16/terraform_0.12.16_darwin_amd64.zip

for Linux (amd64) : https://releases.hashicorp.com/terraform/0.12.26/terraform_0.12.16_linux_amd64.zip

for Windows (64-bit) : https://releases.hashicorp.com/terraform/0.12.16/terraform_0.12.16_windows_amd64.zip

```bash
mv ~/Downloads/terraform /usr/local/bin/terraform
```

then check installation completed :

```bash
terraform --version                                                          
Terraform v0.12.16

Your version of Terraform is out of date! The latest version
is 0.12.26. You can update by downloading from https://www.terraform.io/downloads.html
```