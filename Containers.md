Containers are the third computing model, after bare metal and virtual machines – and containers are here to stay.

Though the container runtime APIs are well suited to managing individual containers, they're woefully inadequate for managing applications that might comprise hundreds of containers spread across multiple hosts.


Containers allow you to have a consistent development environment. For example, a SQL Server 2019 CU2 container that one developer is working with will be identical to another developer.


There's a difference between containers and Docker. A container is a thing that runs a little program package, while Docker is the container runtime and orchestrator.

![image](https://github.com/knowlesy/AZ400/assets/20459678/1c1a8ed6-5c7c-4652-be35-56164a747b2e)
![image](https://github.com/knowlesy/AZ400/assets/20459678/e3be9981-6a00-4a6c-bad5-f1b8c16a327a)

![image](https://github.com/knowlesy/AZ400/assets/20459678/465963f6-31a1-4602-9405-6be8ef88a55f)
![image](https://github.com/knowlesy/AZ400/assets/20459678/c52b579f-56f3-4dfb-9547-f4e6de1ba2fa)

Breakdown of stages
* The first stage provides the base of our optimized runtime image. Notice it derives from mcr.microsoft.com/dotnet/core/aspnet:3.1.

We would specify extra production configurations, such as registry configurations, MSIexec of other components. You would hand off any of those environment configurations to your ops folks to prepare the VM.

* The second stage is our build environment. mcr.microsoft.com/dotnet/core/sdk:3.1 This includes everything we need to compile our code. From here, we have compiled binaries we can publish or test—more on testing in a moment.

The third stage derives from our build stage. It takes the compiled output and "publishes" them in .NET terms.

* Publish means taking all the output required to deploy your "app/publish/service/component" and placing it in a single directory. It would include your compiled binaries, graphics (images), JavaScript, and so on.

* The fourth stage takes the published output and places it in the optimized image we defined in the first stage

Try to avoid creating overly complex container images that couple together several applications.

It would be best to consider using docker volume support to maintain the isolation of your application and its data. Volumes are persistent storage mechanisms that exist outside the lifespan of a container.
