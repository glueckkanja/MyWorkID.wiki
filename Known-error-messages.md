Here you will find a list with known error messages and solutions. You can also search in the [issues](/glueckkanja/MyWorkID/issues).

## Converged UserCredentialPolicy does not allow creating or updating this authentication method

This indicates that you have not enabled the **Temporary Access Pass** authentication method. Please enable it as described in the **[Preparations](/glueckkanja/MyWorkID/wiki/Preparations#entra-id---authentication-methods)**

## Premium features cannot be used until billing is enabled by the admin

Face Check with Microsoft Entra Verified ID is billed by Face Check and must be connected to an Azure subscription. See [https://aka.ms/fcbilling](https://aka.ms/fcbilling) for more information and setup instructions.

## Retrieving directory role for template ID "c4e39bd9-1100-46d3-8c65-fb160da0071f": result was nil

There is a [reported bug](https://github.com/hashicorp/terraform-provider-azuread/issues/1526) in the Terraform Entra ID provider that prevents the role to get enabled by the provider itself. You must the role manually using Microsoft Graph.

```powershell
Connect-MgGraph -Identity -NoWelcome
New-MgDirectoryRole -RoleTemplateId c4e39bd9-1100-46d3-8c65-fb160da0071f
```
