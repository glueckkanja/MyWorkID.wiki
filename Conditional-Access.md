We recommend to configure the following Conditional Access Policies to integrate MyWorkID into the automated response of Microsoft Entra ID Protection and enforce authentication by phishing-resistant authentication method for a strong security baseline of self-services of the user identity.

> [!CAUTION]
> Make sure you have excluded emergency access accounts (Break Glass), On-Premises Synchronization Accounts and other user accounts which should be not applied to your Conditional Access baseline. Make sure, the described policies will be evaluated in report-only mode and consider a staged deployment.

## Block all access except to MyWorkID when User Risk is High
This policy will allow to block any cloud resource for a risky user but offers the opportunity to remediate the risk by using MyWorkId.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Conditional Access Administrator](../role-based-access-control/permissions-reference.md#conditional-access-administrator).
1. Browse to **Protection** > **Conditional Access** > **Policies**.
1. Select **New policy**.
1. Give your policy a name, for example _"Block all access except to MyWorkID when User Risk is High"_
1. Under **Assignments**, select **Users or workload identities**.
   1. Under **Include**, select **All users**.
   1. Under **Exclude**, select **Users and groups** and choose your organization's emergency access or any other service accounts which must be excluded from user baseline policies.
1. Under **Target resources** > **Resources (formerly cloud apps)** > **Include**, select **All resources (formerly 'All cloud apps')**.
   1. Switch to **Exclude**, choose **Select resources** and click on **Select** to choose the MyWorkID WebApp frontend app (Default name: ar-MyWorkID-frontend)
1. Under **Conditions** > **Sign-in risk**, set **Configure** to **Yes**. 
   1. Under **Select the sign-in risk level this policy will apply to**, select **High**. This would be our general advice and might be different for each organization or use case.
   1. Select **Done**.

   <img width="1053" alt="image" src="https://github.com/user-attachments/assets/47531e61-a236-4009-9cae-6703d61c048e" />
1. Under **Access controls** > **Grant**, select **Block access**.
   <img width="1053" alt="image" src="https://github.com/user-attachments/assets/70374614-d135-4f8e-bb7d-2b672083e96d" />
1. Confirm your settings and set **Enable policy** to **Report-only**.
1. Select **Create** to create to enable your policy.

After administrators confirm the settings using [report-only mode](howto-conditional-access-insights-reporting.md), they can move the **Enable policy** toggle from **Report-only** to **On**.

## Maximum Dismissible Risk Level

The `max_dismissible_risk_level` setting controls the highest user risk level that users may dismiss themselves via MyWorkID self-service. If a user's current risk level exceeds this threshold, the dismiss option is disabled and the user must contact an administrator to have their risk cleared.

> [!IMPORTANT]
> The recommended default value is **Low**. This ensures that only low-severity risk detections are eligible for self-service remediation, while Medium and High risk events — which typically indicate more serious security incidents — require administrator involvement.

This setting works in tandem with the Conditional Access policy above. Users blocked due to High user risk can still reach MyWorkID, but `max_dismissible_risk_level` governs whether they can resolve the risk themselves or must escalate to an administrator.

You can configure this value via the `max_dismissible_risk_level` variable in your Terraform configuration (see [Installation](./Installation#settings)). Accepted values are `Low`, `Medium`, and `High`.

## Require phishing-resistant authentication method for MyWorkID
This policy will require phishing-resistant authentication methods to sign-in to MyWorkID.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Conditional Access Administrator](../role-based-access-control/permissions-reference.md#conditional-access-administrator).
1. Browse to **Protection** > **Conditional Access** > **Policies**.
1. Select **New policy**.
1. Give your policy a name, for example: _"Require phishing-resistant authentication method for MyWorkID"_
1. Under **Assignments**, select **Users or workload identities**.
   1. Under **Include**, select **All users**.
> [!TIP]
> We are not recommending to exclude your organization's emergency access or any other service accounts from this policy. They should be not in scope of using MyWorkID.
1. Under **Target resources** > **Resources (formerly cloud apps)** > **Include**, select **Select resources**.
   1. Click on **Select** to choose the MyWorkID WebApp frontend app (Default name: ar-MyWorkID-frontend)
   <img width="1053" alt="image" src="https://github.com/user-attachments/assets/2fb9866b-7474-447f-89ee-eadbe0e7dd09" />
1. Under **Access controls** > **Grant**, select **Grant access**.
   1. Select **Require authentication strength**, then select the built-in **Phishing-resistant MFA** from the list.
   1. Select **Select**.
   <img width="1053" alt="image" src="https://github.com/user-attachments/assets/f450f026-8caa-44c7-bd0d-3bef5179d884" />

1. Confirm your settings and set **Enable policy** to **Report-only**.
1. Select **Create** to create to enable your policy.

After administrators confirm the settings using [report-only mode](howto-conditional-access-insights-reporting.md), they can move the **Enable policy** toggle from **Report-only** to **On**.

## Authentication Context (optional)
As already mentioned, MyWorkID supports integration to Conditional Access authentication context for self service requests in the portal (e.g., request Temporary Access Pass and performing User Verification). Design your own policies based on organizational or security requirements. For example, require compliant device for requesting Temporary Access Pass or dismiss user risk).

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Conditional Access Administrator](../role-based-access-control/permissions-reference.md#conditional-access-administrator).
1. Browse to **Protection** > **Conditional Access** > **Policies**.
1. Select **New policy**.
1. Give your policy a name, for example _"Require compliant device for create TAP in MyWorkId"_
1. Under **Assignments**, select **Users or workload identities**.
   1. Under **Include**, select **All users**.
1. Under **Target resources** > **Authentication Context** (instead of default, **Resources (formerly cloud apps)**)
   1. Select the authentication contexts the policy should apply to, in this example: Create TAP
   ![image](https://github.com/user-attachments/assets/ed11e39e-b663-4673-b2dd-35d7d71dbb70)
1. Under **Access controls** > **Grant**.
   1. Select **Require device to be marked as compliant**.
   1. Select **Select**.
1. Confirm your settings and set **Enable policy** to **Report-only**.
1. Select **Create** to create to enable your policy.


**Next step: [Custom Domain](./Custom-Domain)**