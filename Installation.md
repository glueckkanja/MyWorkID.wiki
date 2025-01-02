How to install MyWorkID

## Terraform Backend

To deploy the required resources in your tenant we use Terraform. One of the requirements to do this in a safe and repeatable way is to create a Terraform backend storage.

1. Create a new Storage Account
1. Create a container within the Storage Account
1. Assign your user the appropriate permissions on the storage account (e.g. Storage Table Data Contributor)
1. Create the backend.tf file according to the example, but replace the values with the ones from your environment.
1. Run `terraform init`

If you don't create a backend.tf file the configuration will be safed locally on the executing machine. Make sure to back it up somewhere safe. You can migrate this to an Azure storage account later on as well.

## Terraform Configuration

Create a file named tenantname_config.auto.tfvars and add the configuration from this example. Modify the variables to match your environment.

Run `terraform apply`. Review the proposed changes and approve them by typing yes and press enter to start the installation.
