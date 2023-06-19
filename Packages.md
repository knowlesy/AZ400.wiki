
• NuGet packages (pronounced "new get") are a standard used for .NET code artifacts. It includes .NET assemblies and related files, tooling, and sometimes only metadata. NuGet defines the way packages are created, stored, and consumed. A NuGet package is essentially a compressed folder structure with files in ZIP format and has the .nupkg extension. See also An introduction to NuGet.

• NPM An NPM package is used for JavaScript development. It originates from node.js development, where it's the default packaging format. An NPM package is a file or folder containing JavaScript files and a package.json file describing the package's metadata. For node.js, the package usually includes one or more modules that can be loaded once the package is consumed. See also About packages and modules.

• Maven is used for Java-based projects. Each package has a Project Object Model file describing the project's metadata and is the basic unit for defining a package and working with it.

• PyPi The Python Package Index, abbreviated as PyPI and known as the Cheese Shop, is the official third-party software repository for Python.

• Docker packages are called images and contain complete and self-contained deployments of components. A Docker image commonly represents a software component that can be hosted and executed by itself without any dependencies on other images. Docker images are layered and might be dependent on other images as their basis. Such images are referred to as base images.

From <https://learn.microsoft.com/en-gb/training/modules/understand-package-management/2-explore-packages> 




The developer flow will follow this general pattern:

* Identify a required dependency in your codebase.
* Find a component that satisfies the requirements for the project.
* Search the package sources for a package offering a correct component version.
* Install the package into the codebase and development machine.
* Create the software implementation that uses the new components from the package


When you release a package, it's important to ensure that all the package dependencies are also available. Azure Artifacts recommend using upstream sources to publish and consume package dependencies. When a package is consumed from an upstream source for the first time, a copy of that package is saved in the feed, so even if the upstream source goes down, your copy will remain available to you and your customers.
