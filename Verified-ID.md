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

## Require verification for sensitive actions (optional)

By default the Verified ID face check is a standalone feature. You can additionally require users to complete a face check before they may perform the sensitive self-service actions **reset password**, **generate Temporary Access Pass** and **dismiss user risk**. The feature is disabled by default, so existing deployments are not affected.

Configure it with the following variables in your `config.auto.tfvars` (see [Installation](./Installation)):

| Variable | Description | Default |
| --- | --- | --- |
| verified_id_requirement_enabled | Set to `true` to require a Verified ID face check before the sensitive actions above. | false |
| verified_id_validity_in_minutes | How long (in minutes) a successful face check counts as recent. Only relevant if `verified_id_requirement_enabled` is `true`. | not set |

```hcl
verified_id_requirement_enabled = true
verified_id_validity_in_minutes = 1440
```

The time of the last successful face check is read from the custom security attribute configured via `verified_id_verify_security_attribute_set` and `verified_id_verify_security_attribute` (see [Entra Custom security attributes](#entra-custom-security-attributes)).

### Validity window vs. per-action verification

* **`verified_id_validity_in_minutes` > 0**: a face check unlocks all sensitive actions until the configured time has passed. For example, `1440` allows any of the actions for 24 hours after a successful check.
* **Not set or `0`**: every action requires its own face check. The check is bound to the action it was started for and cannot be used for another one. It must be used within 10 minutes and is consumed by the action. If the action fails, the verification is given back so the user does not have to verify again.

If a user performs an action without a valid verification, the API responds with HTTP 403 and the user is asked to verify first.

**Next step: [Final setup steps](./Final-steps)**
