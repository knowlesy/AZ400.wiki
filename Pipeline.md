<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-GB style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>



Feature | YAML | Classic   Build | Classic   Release | Notes
-- | -- | -- | -- | --
Agents | Yes | Yes | Yes | Specifies   a required resource on which the pipeline runs.
Approvals | Yes | No | Yes | Defines   a set of validations required before completing a deployment stage.
Artifacts | Yes | Yes | Yes | Supports   publishing or consuming different package types.
Caching | Yes | Yes | No | Reduces   build time by allowing outputs or downloaded dependencies from one run to be   reused in later runs. In Preview, available with Azure Pipelines only.
Conditions | Yes | Yes | Yes | Specifies   conditions to be met before running a job.
Container   jobs | Yes | No | No | Specifies   jobs to run in a container.
Demands | Yes | Yes | Yes | Ensures   pipeline requirements are met before running a pipeline stage. Requires   self-hosted agents.
Dependencies | Yes | Yes | Yes | Specifies   a requirement that must be met to run the next job or stage.
Deployment   groups | Yes | No | Yes | Defines   a logical set of deployment target machines.
Deployment   group jobs | No | No | Yes | Specifies   a job to release to a deployment group.
Deployment   jobs | Yes | No | No | Defines   the deployment steps. Requires Multi-stage pipelines experience.
Environment | Yes | No | No | Represents   a collection of resources targeted for deployment. Available with Azure   Pipelines only.
Gates | No | No | Yes | Supports   automatic collection and evaluation of external health signals before   completing a release stage. Available with Azure Pipelines only.
Jobs | Yes | Yes | Yes | Defines   the execution sequence of a set of steps.
Service   connections | Yes | Yes | Yes | Enables   a connection to a remote service that is required to execute tasks in a job.
Service   containers | Yes | No | No | Enables   you to manage the lifecycle of a containerized service.
Stages | Yes | No | Yes | Organizes   jobs within a pipeline.
Task   groups | No | Yes | Yes | Encapsulates   a sequence of tasks into a single reusable task. If using YAML, see   templates.
Tasks | Yes | Yes | Yes | Defines   the building blocks that make up a pipeline.
Templates | Yes | No | No | Defines   reusable content, logic, and parameters.
Triggers | Yes | Yes | Yes | Defines   the event that causes a pipeline to run.
Variables | Yes | Yes | Yes | Represents   a value to be replaced by data to pass to the pipeline.
Variable   groups | Yes | Yes | Yes | Use   to store values that you want to control and make available across multiple   pipelines.



</div>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p><cite style='margin:0in;font-family:Calibri;font-size:9.0pt;color:#595959'>From
&lt;<a
href="https://learn.microsoft.com/en-gb/training/modules/create-release-pipeline-devops/2-describe-azure-devops-capabilities">https://learn.microsoft.com/en-gb/training/modules/create-release-pipeline-devops/2-describe-azure-devops-capabilities</a>&gt;
</cite></p>

<!--EndFragment-->
</body>

</html>

The first component in a release pipeline is an artifact:

* Artifacts can come from different sources.
* The most common source is a package from a build pipeline.
* Another commonly seen artifact source is, for example, source control.
* Furthermore, a release pipeline has a trigger: the mechanism that starts a new release.

A **trigger** can be:

* A manual trigger, where people start to release by hand.
* A scheduled trigger, where a release is triggered based on a specific time.
* A continuous deployment trigger, where another event triggers a release. For example, a completed build.

The frequency of deployment, or cadence, differs from stage to stage.

A typical scenario we often see is continuous deployment during the development stage.

Every new change ends up there once it's completed and builds.

Deploying to the next phase doesn't always occur multiple times but only at night.

When designing your release strategy, choose your triggers carefully and consider the required release cadence.

Some things we need to take into consideration are:

* What is your target environment?
* Does one team use it, or do multiple teams use it?
* If a single team uses it, you can deploy it frequently. Otherwise, it would be best if you were a bit more careful.
* Who are the users? Do they want a new version multiple times a day?
* How long does it take to deploy?
* Is there downtime? What happens to performance? Are users affected?


You can organize your build or release pipeline into jobs. Every build or deployment pipeline has at least one job.

* A job is a series of tasks that run sequentially on the same target. It can be a Windows server, a Linux server, a container, or a deployment group.


* **A task group** allows you to encapsulate a sequence of tasks, already defined in a build or a release pipeline, into a single reusable task that can be added to a build or release pipeline, just like any other task.



Task groups are a way to standardize and centrally manage deployment steps for all your applications.
Task groups are a way to standardize and centrally manage deployment steps for all your applications. When you include a task group in your definitions, and then make a change centrally to the task group, the change is automatically reflected in all the definitions that use the task group. There is no need to change each one individually.



Variables give you a convenient way to get critical bits of data into various parts of the pipeline.


Choose a release pipeline variable when you need to use the same value across all the stages and tasks in the release pipeline, and you want to change the value in a single place.

A variable group stores values that you want to make available across multiple builds and release pipelines.

**Examples**

* Store the username and password for a shared server.
* Store a share connection string.
* Store the geolocation of an application.

