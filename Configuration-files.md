**Configuration store:** The underlying store used to store the configuration, while it can be a simple file, but in a distributed application, it needs to be a reliable store that can work across environments. The store is responsible for persisting values that modify the application's behavior per environment but aren't sensitive and don't require any encryption or HSM modules.

**Secret store:** While you can store configuration and secrets together, it violates our separation of concern principle, so the recommendation is to use a different store for persisting secrets. It allows a secure channel for sensitive configuration data such as ConnectionStrings, enables the operations team to have Credentials, Certificate, Token in one repository, and minimizes the security risk if the Configuration Store gets compromised.


There are two general approaches to naming keys used for configuration data: flat or hierarchical.

These methods are similar from an application usage standpoint, but hierarchical naming offers several advantages:

* Easier to read. Instead of one long sequence of characters, delimiters in a hierarchical key name function as spaces in a sentence.
* Easier to manage. A key name hierarchy represents logical groups of configuration data.
* Easier to use. It's simpler to write a query that pattern-matches keys in a hierarchical structure and retrieves only a portion of configuration data.

Configuration Custodian. It includes CRUD on keys, ensuring the security of secrets, regeneration of keys and tokens, defining configuration settings such as Log levels for each environment.

**Key values** in App Configuration can optionally have a label attribute.

**Labels** are used to differentiate key values with the same key.

it's worth noting that Azure App Configuration Service can be used to store and manage feature flags. (It's also known as feature toggles, feature switches, and other names).

* Feature flag: A feature flag is a variable with a binary state of on or off. The feature flag also has an associated code block. The state of the feature flag triggers whether the code block runs or not.
* Feature manager: A feature manager is an application package that handles the lifecycle of all the feature flags in an application. The feature manager typically provides more functionality, such as caching feature flags and updating their states.
* Filter: A filter is a rule for evaluating the state of a feature flag. A user group, a device or browser type, a geographic location, and a time window are all examples of what a filter can represent.



To use feature flags effectively, you need to externalize all the feature flags used in an application.

This approach allows you to change feature flag states without modifying and redeploying the application itself.

Azure App Configuration is designed to be a centralized repository for feature flags.
![image](https://github.com/knowlesy/AZ400/assets/20459678/1909f700-2805-404c-b075-ec4fb920f664)
