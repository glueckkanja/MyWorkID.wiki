If you want to use the employee verification feature of MyWorkID you need to setup a Microsoft Entra Verified ID instance. This is out of scope of this documentation but you can follow the ["Quick Microsoft Entra Verified ID setup"](https://learn.microsoft.com/en-us/entra/verified-id/verifiable-credentials-configure-tenant-quick)" documentation to get started.

For all subsequent steps we assume you have Verified ID setup in your tenant.

## Key Vault

As part of the terraform deployment a Key Vault is created. You must add two secrets for the Verified ID configuration.

1. Assign your own user the "Key Vault Secrets Officer" role to manage the actual secrets
1. Select **Secrets**, **Generate/Import** and create the following secrets

| Secret Name | Value |
| --- | --- |
| VerifiedId-DecentralizedIdentifier | [Decentralized identifier (DID) of your tenant](https://entra.microsoft.com/#view/Microsoft_AAD_DecentralizedIdentity/IssuerSettingsBlade) |
| VerifiedId-JwtSigningKey | Random Signing Key - Optional, will be auto generated if not set |

## Entra Custom security attributes

The custom security attributes are used to store the last verification date.

Your users needs to be assigned the role "Attribute Definition Administrator" to manage these settings, even if you are "Global Administrator".

1. https://entra.microsoft.com/#view/Microsoft_AAD_IAM/CustomAttributesCatalogAttributeSetsBlade
1. Select **Add attribute set** and add \
   Attribute set name: **MyWorkID** \
   Description: **Verify personnel through MyWorkID**
1. Select the newly created attribute set and **Add attribute** \
   Attribute name: **lastVerifiedFaceCheck** \
   Description: **The last time when the person has verified itself** \
   Data type: **string** \
   Allow multiple values to be assigned: **No** \
   Only allow predefined values to be assigned: **No**

## Assign read permission for the service desk

To allow the service desk to actually read this information you must assign them the **Attribute Assignment Reader** on this attribute.

> [!NOTE]
> The security group must be [role assignable](https://learn.microsoft.com/entra/identity/role-based-access-control/groups-create-eligible) in Entra ID

1. Select **Roles and administrators** in the context of the attribute set **MyWorkID**
1. **Add assignments** and select the appropriate security group. This group must have the flag **Microsoft Entra roles can be assigned to the group** enabled

**Next step: [Final setup steps](./Final-steps)**
