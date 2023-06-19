## Service principal
To access resources, an entity must be represented by a security principal. To connect, the entity must know:

* TenantID.
* ApplicationID.
* Client Secret.


Another authentication mechanism offered by Azure AD is Managed identities.

Imagine that you need to connect from an Azure Data Factory (ADF) to an Azure SQL Database. What identity should ADF present to the database?

ADF SQL Identity.

The traditional answer would have been to use SQL Authentication with a username and password. It leaves yet another credential that needs to be managed on an ongoing basis.


Many Azure services expose their own identity. It isn't an identity that you need to manage. For example, you don't need to worry about password policies and so on.

You can assign permissions to that identity, as with any other Azure AD identity.

* System-assigned - It's the types of identities described above. Many, but not all, services expose these identities.
* User-assigned - you can create a managed identity as an Azure resource. It can then be assigned to one or more instances of a service.


Azure Key Vault helps solve the following problems:

**Secrets management** - Azure Key Vault can be used to store securely and tightly control access to tokens, passwords, certificates, API keys, and other secrets.

**Key management** - Azure Key Vault can also be used as a key management solution. Azure Key Vault makes it easy to create and control the encryption keys used to encrypt your data.

**Certificate management** - Azure Key Vault is also a service that lets you easily provision, manage, and deploy public and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with Azure. And your internal connected resources.

Store secrets backed by hardware security modules - The secrets and keys can be protected by software or FIPS 140-2 Level 2 validates HSMs.

The HSMs used are Federal Information Processing Standards (FIPS) 140-2 Level 2 validated.

Once you've created a couple of Key Vaults, you'll want to monitor how and when your keys and secrets are accessed.

You can do it by enabling logging for Key Vault. You can configure Azure Key Vault to:

* Archive to a storage account.
* Stream to an Event Hubs.
* Send the logs to Log Analytics.

As a secure store in Azure, Key Vault has been used to simplify scenarios like Azure Disk Encryption, the always encrypted functionality in SQL Server and Azure SQL Database, Azure web apps.

Key Vault itself can integrate with storage accounts, Event Hubs, and log analytics.

While you can store configuration and secrets together, it violates our separation of concern principle, so the recommendation is to use a different store for persisting secrets.

It allows a secure channel for sensitive configuration data, such as ConnectionStrings.

It enables the operations team to have credentials, certificates, tokens in one repository and minimizes the security risk if the Configuration Store gets compromised.
![image](https://github.com/knowlesy/AZ400/assets/20459678/eabfab9a-819f-4769-a241-4c129127d521)

Perimeter-class security is no longer viable in such a distributed environment, so companies must adopt more micro-level security across applications and infrastructure and have multiple lines of defense.


Secure DevOps addresses broader questions, such as:

	• Is my pipeline consuming third-party components, and are they secure?
	• Are there known vulnerabilities within any of the third-party software we use?
	• How quickly can I detect vulnerabilities (also called time to detect)?
	• How quickly can I remediate identified vulnerabilities (also known as time to remediate)?

![image](https://github.com/knowlesy/AZ400/assets/20459678/1c32e5c5-d3be-4f4f-92d9-83e9ac9f123b)

There are five major threat modeling steps:

Defining security requirements.
Creating an application diagram.
Identifying threats.
Mitigating threats.
Validating that threats have been mitigated.

• First, there's a general knowledge problem. Many developers and other staff assume they understand security, but they don't. Cybersecurity is a constantly evolving discipline. A program of ongoing education and training is essential.
• Second, we need to ensure that the code is created correctly and securely implements the required features, and we need to make sure that the features were designed with security in mind in the first place.
• Third, we need to ensure that the application follows the rules and regulations required to meet. We need to test it while building the code and retest it periodically, even after deployment.

From <https://learn.microsoft.com/en-gb/training/modules/software-composition-analysis/2-inspect-validate-code-bases-for-compliance> 

Secure development must be part of the development life cycle. It's even more important for critical applications and those who process sensitive or highly confidential information.

To correctly interpret the results of scanning tools, you need to be aware of some aspects:

	• False positives It's essential to verify the findings to be real positives in the scan results. The tooling is an automated way to scan and might be misinterpreting specific vulnerabilities. In the triaging of the finding in the scan results, you should be aware that some findings might not be correct. Such results are called false positives, established by human interpretation and expertise. One must not declare a result a false positive too quickly. On the other hand, scan results aren't guaranteed to be 100% accurate.
	• Security bug bar Most likely, many security vulnerabilities will be detected—some of these false positives, but still many findings. More findings can often be handled or mitigated, given a certain amount of time and money. In such cases, there must be a security bug bar indicating the level of vulnerabilities that must be fixed before the security risks are acceptable enough to take the software into production. The bug bar makes sure that it's clear what must be taken care of and what might be done if time and resources are left.

From <https://learn.microsoft.com/en-gb/training/modules/software-composition-analysis/8-interpret-alerts-from-scanner-tools> 

Technical debt can be classified as the measure between the codebase's current state and an optimal state.

OWASP regularly publishes a set of Secure Coding Practices. Their guidelines currently cover advice in the following areas:

	• Input Validation
	• Output Encoding
	• Authentication and Password Management
	• Session Management
	• Access Control
	• Cryptographic Practices
	• Error Handling and Logging
	• Data Protection
	• Communication Security
	• System Configuration
	• Database Security
	• File Management
	• Memory Management
	• General Coding Practices

From <https://learn.microsoft.com/en-gb/training/modules/owasp-and-dynamic-analyzers/2-plan-implement-owasp-secure-coding-practices> 

ZAP is a free penetration testing tool for beginners to professionals. ZAP includes an API and a weekly docker container image to integrate into your deployment process.
