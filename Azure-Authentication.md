### What are Azure service principals?
Think of an Azure service principal as a proxy account, or identity, that represents your app or service. This account is managed by Azure Active Directory (Azure AD). You grant the service principal access to the Azure resources that you need. Use the service principal instead of embedding credentials or creating a dummy account for your app.

Azure AD applications must be assigned roles to work with other services. 

* Certificate: You generate a certificate locally, and then upload the .cer, .pem, or .crt file. A certificate is commonly referred to as a public key.
* Client secret: This complex secret string is generated in Azure. A client secret is also known as an application password.

When to use

* Your application or service is running on-premises.
* The resources or applications that you need to access don't support managed identities.

### Managed Identities

Using managed identities is the recommended way for applications hosted in Azure to authenticate to Azure resources and services. 

When you use managed identities, you don't need to include authentication information in your code or make it available as part of application accessible configuration files. Managed identities provide an identity for applications to use when connecting to resources that support Azure AD authentication. Applications may use the managed identity to obtain Azure AD tokens.

* Client ID: A unique ID linked to the Azure AD application and service principal that was created when you provisioned the identity.
* Object ID: The service principal object of the managed identity.
* Azure Instance Metadata Service: A REST API that's enabled when Azure Resource Manager provisions a VM. The endpoint is accessible only from within the VM.

**system-assigned managed identities** directly on an Azure service instance, such as a VM. When you enable managed identities, Azure creates a service principal through Azure Resource Manager. A system-assigned managed identity has its lifecycle linked to the resource instance where it was created. For example:

* If you have two VMs and you want to use system-assigned managed identities, you need to enable managed identities on each VM.
* If the resource is deleted, so is the managed identity. A resource can have only one system-assigned managed identity.

Process 
1. The VM sends a request for a managed identity.
2. In Azure Active Directory (Azure AD), a service principal is created for the VM within the tenant that the subscription trusts.
3. Azure Resource Manager updates the Azure Instance Metadata Service identity endpoint with the service principal client ID and certificate.
4. The new service principal information is used to grant the VM access to Azure resources. To give your app access to the key vault, use role-based access control (RBAC) in Azure AD. Assign the required role to the VM's service principal. For example, you could assign the Reader or Contributor roles.
5. A call is made to Azure AD to request an access token by using the client ID and certificate.
6. Azure AD returns a JSON Web Token access token.

**User-assigned managed identities **are created as standalone Azure resources. They are independent of any app or service instance. When a user-assigned managed identity is provisioned, Azure creates a service principal just as it does for a system-assigned managed identity.

However, a user-assigned managed identity isn't tied to a specific resource, so you can assign it to more than one application. For example:

If your web app is deployed on 10 front-end VMs, you create a user-assigned managed identity for the app, grant the managed identity the necessary rights, and then associate it with all 10 VMs.
If you used system-assigned managed identity, you would need 10 identities, and you would have to manage access for each one.


https://learn.microsoft.com/en-us/training/modules/authenticate-apps-with-managed-identities/