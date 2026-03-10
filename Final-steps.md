## Entra ID Delegated Permissions

> [!NOTE]
> Only required if **skip_actions_requiring_global_admin** is set to **true**. But you can add additional groups or replace the default groups with i.e. dynamic groups. Be aware that as of March 2026 Entra does not support nested group memberships.

After the initial setup is done you must grant the required permissions to the Application registrations in Entra ID. 

Search for "ar-MyWorkID-frontend" and grant admin consent.

### Assign application roles

> [!NOTE]
> Only required if **skip_creation_backend_access_groups** is set to **true**

Select the "ar-MyWorkID-backend" in the Enterprise Applications, "Users and groups" and assign the security groups created earlier to the respective roles.

* sec - MyWorkID - Password Reset
* sec - MyWorkID - Create TAP
* sec - MyWorkID - Dismiss User Risk
* sec - MyWorkID - Validate Identity

## Company Branding

1. Access the Entra Portal, **Company Branding** https://entra.microsoft.com/#view/Microsoft_AAD_UsersAndTenants/CompanyBrandingOverview.ReactView
1. In the tab **Sign-in form** enable **Self-service password reset** and add you MyWorkID URL as **Common URL** and **Access MyWorkID** as *Account collection display text* and *Password collection display text*
1. **Review + save** the changes.

Changes to the company branding can take up to an hour before they are propagated to all Entra ID login instances.

![image](https://github.com/user-attachments/assets/cd2028ea-b70f-4e38-b69b-5aaa7984530c)
