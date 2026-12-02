## Open Azure Cloud Shell

We highly recommend using the Azure Cloud Shell to run Terraform. It's preinstalled and you are already authenticated.
Signin to the [Azure portal](https://portal.azure.com) and start the Azure Cloud Shell. At the first launch you have to select Bash or PowerShell. Select the environment which you feel more comfortable with. When in doubt, always choose PowerShell.

![image](https://github.com/user-attachments/assets/19ab524c-6d57-44b3-bd50-d4c5413dac0a)

## Download MyWorkID

There are two parts to MyWorkID.

1. The GitHub repository that contains the Terraform definition, which is required to deploy the Azure resources for MyWorkID
1. The binaries that will be deployed to the Web App. You can choose to either use them directly from this GitHub repository including automatic updates or download and deploy them manually.

### Terraform code

Clone the repository using git.

```powershell
git clone https://github.com/glueckkanja/MyWorkID/
cd ~/MyWorkID/terraform
```

## Register Azure Resource Provider

To deploy the required resources, some of the resource providers have to be manually registered.

```sh
az account set --subscription YOURSUBSCRIPTIONID
az provider register --namespace Microsoft.ManagedIdentity --wait
az provider register --namespace Microsoft.KeyVault --wait
az provider register --namespace Microsoft.Web --wait
az provider register --namespace Microsoft.Insights --wait
az provider register --namespace Microsoft.OperationalInsights --wait
```

## Deploy Terraform Backend

To deploy the required resources in your tenant you must use Terraform. One of the requirements to do this in a safe and repeatable way is to create a Terraform backend storage. This will store all configuration settings for you, making it easier to run an update in a few months, without recreating all settings again. For this you need to create an Azure Storage account to store the data.

1. Create a Resource Group to store the terraform configuration (e.g. **rg-myworkid-terraform**)
1. Create a new locally-redundant Storage Account. The name must be globally unique.
1. Create a container within the Storage Account (e.g. **myworkid**)
1. Assign your user the Azure role **Storage Blob Data Owner** on the scope of the storage account
1. Open to the Cloud Shell and switch to the terraform directory
   ```
   cd ~/MyWorkID/terraform
   ```
1. Create a backend.tf file according to the example, but replace the values with the ones from your environment.
   ```sh
   touch backend.tf
   ```
   Use either `code` or `vi` to edit the file.
   ```tf
   # This backend config is an example. Modify it to match you environment
   terraform {
     backend "azurerm" {
       tenant_id            = "YOUR-TENANTID"
       subscription_id      = "YOUR-SUBSCRIPTIONID"
       resource_group_name  = "rg-myworkid-terraform"
       storage_account_name = "YOUR_STORAGEACCOUNTNAME"
       container_name       = "YOUR-STORAGECONTAINERNAME"
       key                  = "prod.terraform.tfstate"
       use_azuread_auth     = true
     }
   }
   ```
1. Run `terraform init`

> [!IMPORTANT]
> Should you receive a permission error please close the Cloud Shell refresh your credentials. (e.g. logout and login again)

> [!CAUTION]
> If you don't create a backend.tf file the configuration will be saved locally on the executing machine.
> Make sure to back it up somewhere safe as this state is required for future updates.

## Terraform Configuration

1. Copy the **config.auto.tfvars.sample** to to e.g. **config.auto.tfvars** and change the configuration as needed.
> [!IMPORTANT]
> Modify the variables to match **your** environment.

### Settings

| Parameter                                        | Description                                                                                                                                  | Default Value            |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| tenant_id                                        | Your tenant id                                                                                                                               |                          |
| subscription_id                                  | Subscription Id to host MyWorkID                                                                                                             |                          |
| resource_group_name                              | Resource Group to host MyWorkID                                                                                                              | rg-MyWorkID              |
| resource_location                                | Location to host MyWorkID                                                                                                                    | westeurope               |
| api_name                                         | Name of the to be created AppService that hosts the api. Note this has to be **globally** unique and follow [Microsofts naming rules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules#microsoftweb).                                                          |
| enable_auto_update | Automatically update MyWorkID binaries from the latest GitHub release. If set to false the binaries have to deployed manually | true | 
| custom_domain | If you plan to use a custom URL for MyWorkID | `[""]`
| backed_appreg_name                               |                                                                                                                                              | ar-MyWorkID-backend      |
| frontend_appreg_name                             |                                                                                                                                              | ar-MyWorkID-frontend     |
| dismiss_user_risk_auth_context_id                | AuthContext Id configured that is challenged for the dismissUser action                                                                      | c1                       |
| generate_tap_auth_context_id                     | AuthContext Id configured that is challenged for the generateTAP action                                                                      | c1                       |
| reset_password_auth_context_id                   | AuthContext Id configured that is challenged for the resetPassword action                                                                    | c1                       |
| skip_creation_backend_access_groups | Skip the creation of Entra ID security groups | false |
| skip_actions_requiring_global_admin              | Skip actions that require global admin permissions. If set to true you will have to set some settings, like the permission grants, manually. | false                    |
| verified_id_jwt_signing_key_secret_name          | KeyVault secret name for the signing key of the jwt used int the verifiedId callback                                                         | VerifiedId-JwtSigningKey |
| verified_id_decentralized_identifier_secret_name | KeyVault secret name for the [decentralized identifier]((https://learn.microsoft.com/en-us/entra/verified-id/verifiable-credentials-configure-verifier#gather-tenant-details-to-set-up-your-sample-application)) of the tenant                                                                          | VerifiedId-DecentralizedIdentifier   |
| verified_id_verify_security_attribute_set        | The name of the custom security attribute set where the last verified date should be stored.                                                 | MyWorkID                 |
| verified_id_verify_security_attribute            | The name of the custom security attribute where the last verified date should be stored.                                                     | lastVerifiedFaceCheck    |
| verified_id_face_match_confidence_threshold      | Minimum face match confidence threshold (50-100) required for Verified ID face verification.                                                 | 70                       |
| verified_id_requirement_enabled                  | Require a recent Verified ID face check before users can reset their password, generate a Temporary Access Pass or dismiss their user risk. See [Verified ID](./Verified-ID#require-verification-for-sensitive-actions-optional). | false                    |
| verified_id_validity_in_minutes                  | How long (in minutes) a successful Verified ID face check counts as recent. Only relevant if **verified_id_requirement_enabled** is true. If not set or 0, every action requires its own face check, which must be used within 10 minutes. | not set (every action)   |
| tap_lifetime_in_minutes                          | Lifetime in minutes for generated Temporary Access Passes. Graph API enforces 60-480 minutes. **Note:** Official Microsoft documentation may show different ranges (e.g., 10-43200), but the actual API validation requires 60-480. | 60                       |
| tap_is_usable_once                               | Determines whether the generated TAP can be used only once. If true, the TAP becomes invalid after first use.                               | false                    |
| max_dismissible_risk_level                       | Override for the maximum risk level a user may dismiss themselves. One of: Low, Medium, High. Defaults to Low when not set.            | Low                      |

> [!CAUTION]
> If **skip_actions_requiring_global_admin** ever was set to **false** a change to **true** will result in the previously set permissions being removed.

### Apply configuration

2. Run `terraform apply`. Review the proposed changes and approve them by typing yes and press enter to start the installation.

If you are using the auto-update mechanism you can move on to the next step **[Conditional Access](./Conditional-Access)**. Otherwise keep reading...

### Troubleshooting

If you already have an existing resource group and can't create a new one with terraform please run the following command to import the existing resource group into the terraform configuration

```bash
terraform import "azurerm_resource_group.main" "/subscriptions/YOURSUBSCRIPTIONID/resourceGroups/YOUR-RESOURCEGROUPNAME
```

### Deploy binaries

> [!NOTE]  
> Only necessary if you don't use the auto-update functionality (**enable_auto_update** = false)

1. You can run the following PowerShell one-liner in your Azure Cloud Shell to download the latest version of MyWorkID.

```powershell
Invoke-WebRequest "https://github.com/glueckkanja/MyWorkID/releases/latest/download/binaries.zip" -OutFile "~/binaries.zip"
```

If you prefer, you can also manually download the latest release of [MyWorkID](https://github.com/glueckkanja/MyWorkID/releases/latest) and upload the zip file to your Azure Cloud Shell environment.

2. Deploy the binaries.zip to your web app. Use `terraform output -raw update_commands` to generate the command for your environment or change the variables manually

```sh
az webapp deploy --resource-group 'YOUR_RESOURCEGROUP' --name 'YOUR_WEBAPPNAME' --src-path binaries.zip --type zip --restart true

```

### Next step

**[Conditional Access](./Conditional-Access)**