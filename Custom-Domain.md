## Add a custom domain

> [!IMPORTANT]
> You **must** have set the terraform variable **custom_redirect_url**, otherwise the redirect URI ist no correctly configured

1. In the Azure portal select the **Web App**
1. In the tab **Custom domains** and click **+ Add custom domain**
1. Select the following settings: \
   Domain provider = All other \
   TLS/SSL certificate = App Service Managed Certificate \
   TLS/SSL type = SNI SSL
1. Enter the domain name and use the provided **Domain validation** information to create the necessary DNS records. \
   For more information about how to create DNS records consult the documentation of your public DNS provider.
1. After the validation passed, select **Add**

If you have additional question, please check the official Microsoft guidance [here](https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-custom-domain).


**Next step: [Verified ID](./Verified-ID)**