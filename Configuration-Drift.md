Configuration drift is the process of a set of resources changing over time from their original deployment state.


DSC consists of three primary parts:

* **Configurations**. These are declarative PowerShell scripts that define and configure instances of resources. Upon running the configuration, DSC (and the resources being called by the configuration) will apply the configuration, ensuring that the system exists in the state laid out by the configuration. DSC configurations are also idempotent: The Local Configuration Manager (LCM) will ensure that machines are configured in whatever state the configuration declares.
* **Resources**. They contain the code that puts and keeps the target of a configuration in the specified state. Resources are in PowerShell modules and can be written to a model as generic as a file or a Windows process or as specific as a Microsoft Internet Information Services (IIS) server or a VM running in Azure.
* **Local Configuration Manager (LCM)**. The LCM runs on the nodes or machines you wish to configure. It's the engine by which DSC facilitates the interaction between resources and configurations. The LCM regularly polls the system using the control flow implemented by resources to maintain the state defined by a configuration. If the system is out of state, the LCM calls the code in resources to apply the configuration according to specified.


here are two methods of implementing DSC:

* Push mode - A user actively applies a configuration to a target node and pushes out the configuration.
* Pull mode is where pull clients are automatically configured to get their desired state configurations from a remote pull service. This remote pull service is provided by a pull server that acts as central control and manager for the configurations, ensures that nodes conform to the desired state, and reports on their compliance status. The pull server can be set up as an SMB-based pull server or an HTTPS-based server. HTTPS-based pull-server uses the Open Data Protocol (OData) with the OData Web service to communicate using REST APIs. It's the model we're most interested in, as it can be centrally managed and controlled. The following diagram provides an outline of the workflow of DSC pull mode.


![image](https://github.com/knowlesy/AZ400/assets/20459678/86408924-1b18-4f51-8222-e2ea630d4237)
![image](https://github.com/knowlesy/AZ400/assets/20459678/0c008a08-7f5c-42e6-9871-37357c1c4b4c)
![image](https://github.com/knowlesy/AZ400/assets/20459678/4354228b-e68e-42f0-826e-ce5dd71eaca9)
![image](https://github.com/knowlesy/AZ400/assets/20459678/61061513-eb2c-446c-abbd-a7a741c1fa0c)


