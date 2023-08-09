As packages get new versions, your codebase can choose when to use a new version of the packages it consumes.

It does so by specifying the specific version of the package it requires. This implies that packages themselves should always have a new version when they change.

However small or large a change, it requires a new version. A component and its package can have independent versions and versioning schemes.

Most commonly, it involves three types of changes:

	• Major change Major indicates that the package and its contents have changed significantly. It often occurs at the introduction of a new version of the package. It can be a redesign of the component. Major changes aren't guaranteed to be compatible and usually have breaking changes from older versions. Major changes might require a large amount of work to adopt the consuming codebase to the new version.
	• Minor change Minor indicates that the package and its contents have extensive modifications but are smaller than a major change. These changes can be backward compatible with the previous version, although they aren't guaranteed to be.
	• Patch A patch or revision is used to indicate that a flaw, bug, or malfunctioning part of the component has been fixed. Usually, It's a backward-compatible version compared to the previous version.

From <https://learn.microsoft.com/en-gb/training/modules/implement-versioning-strategy/2-understand-versioning-of-artifacts> 



_Semantic versioning_ uses a three-part version number and an extra label.
The version has the form of Major.Minor.Patch corresponds to the three types of changes covered in the previous section.
Examples of versions using the semantic versioning scheme are 1.0.0 and 3.7.129. These versions don't have any labels.

From <https://learn.microsoft.com/en-gb/training/modules/implement-versioning-strategy/3-explore-semantic-versioning> 



The label itself can be any text describing the nature of the prerelease.
Examples of these are rc1, beta27, and alpha, forming version numbers like 1.0.0-rc1 is a prerelease for the upcoming 1.0.0 version.

From <https://learn.microsoft.com/en-gb/training/modules/implement-versioning-strategy/3-explore-semantic-versioning> 


Feeds in Azure Artifacts have three different views by default. These views are added when a new feed is created. The three views are:

* **Local**. The @Local view contains all release and prerelease packages and the packages downloaded from upstream sources.
* **Prerelease**. The @Prerelease view contains all packages that have a label in their version number.
* **Release**. The @Release view contains all packages that are considered official releases.

Azure Artifacts has the notion of promoting packages to views to indicate that a version is of a certain quality level.

Release and Prerelease's two views might be sufficient, but you can create more views when you want finer-grained quality levels if necessary, such as alpha and beta.

Pipeline example 

![image](https://github.com/knowlesy/AZ400/assets/20459678/68a38222-5171-4e67-8350-e66c9d606f43)

More info
https://learn.microsoft.com/en-us/azure/devops/pipelines/artifacts/nuget?view=azure-devops&tabs=yaml#package-versioning