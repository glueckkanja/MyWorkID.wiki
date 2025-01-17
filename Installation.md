## Open Azure Cloud Shell

We highly recommend using the Azure Cloud Shell to run Terraform. It's preinstalled and you are already authenticated.
Signin to the [Azure portal](https://portal.azure.com) and start the Azure Cloud Shell. At the first launch you have to select Bash or PowerShell. Select the environment which you feel more comfortable with. When in doubt, always choose PowerShell.

![image](https://github.com/user-attachments/assets/19ab524c-6d57-44b3-bd50-d4c5413dac0a)

## Get myWorkID

Download the latest release of [myWorkID](https://github.com/glueckkanja/my-work-id/releases) and upload the zip file to you Azure Cloud Shell environment.

![image](https://github.com/user-attachments/assets/4a4cb9ec-5869-4ba4-91ec-d9704c88df2b)

Clone the repository using git.

```powershell
git clone https://github.com/glueckkanja/my-work-id
cd my-work-id/terraform
```

## Terraform Backend

To deploy the required resources in your tenant you must use Terraform. One of the requirements to do this in a safe and repeatable way is to create a Terraform backend storage. This will store all configuration settings for you, making it easier to run an update in a few month, without recreating all settings again. For this you need to create an Azure Storage account to store the data.

1. Create a new Storage Account
1. Create a container within the Storage Account
1. Assign your user the appropriate permissions on the storage account (e.g. Storage Table Data Contributor)
1. Create the backend.tf file according to the example, but replace the values with the ones from your environment.
1. Run `terraform init`

If you don't create a backend.tf file the configuration will be saved locally on the executing machine. Make sure to back it up somewhere safe. You can migrate this to an Azure storage account later on as well.

## Terraform Configuration

Create a file named tenantname_config.auto.tfvars and add the configuration from this example. Modify the variables to match **your** environment.

### Sample

```
tenant_id                                        = "YOUR-TENANT-ID"
subscription_id                                  = "YOUR-SUBSCRIPTION-ID"
resource_group_name                              = "rg-myworkid"
resource_location                                = "germanywestcentral"
api_name                                         = "myworkid" # Must be globally unique
dismiss_user_risk_auth_context_id                = "c1"
generate_tap_auth_context_id                     = "c1"
reset_password_auth_context_id                   = "c1"
binaries_zip_path                                = "/home/cloud/PATH-TO-MYWORKID.zip"
verified_id_jwt_signing_key_secret_name          = "VerifiedId-JwtSigningKey"
verified_id_decentralized_identifier_secret_name = "VerifiedId-DecentralizedIdentifier"
verified_id_verify_security_attribute_set        = "myWorkID"
verified_id_verify_security_attribute            = "lastVerifiedIdFaceCheck"
```

Run `terraform apply`. Review the proposed changes and approve them by typing yes and press enter to start the installation.
