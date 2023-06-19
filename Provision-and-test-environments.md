![image](https://github.com/knowlesy/AZ400/assets/20459678/d8e4d276-1635-4092-9352-305dba633962)

We can make four quadrants where each side of the square defines our targets with our tests.

	• Business facing - the tests are more functional and often executed by end users of the system or by specialized testers that know the problem domain well.
	• Supporting the Team - it helps a development team get constant feedback on the product to find bugs fast and deliver a product with quality build-in.
	• Technology facing - the tests are rather technical and non-meaningful to business people. They're typical tests written and executed by the developers in a development team.
	• Critique Product - tests that are there to validate the workings of a product on its functional and non-functional requirements.

From <https://learn.microsoft.com/en-gb/training/modules/configure-provision-environments/4-configure-automated-integration-functional-test-automation> 

The goal for shifting left is to move quality upstream by performing tests early in the pipeline. It represents the phrase "fail fast, fail often" combining test and process improvements reduces the time it takes for tests to be run and the impact of failures later on.

Unit tests: These tests need to be fast and reliable.
One team at Microsoft runs over 60,000 unit tests in parallel in less than 6 minutes, intending to get down to less than a minute.
* Functional tests: Must be independent.
* Defining a test taxonomy is an essential aspect of DevOps. The developers should understand the suitable types of tests in different scenarios.
* L0 tests are a broad class of fast in-memory unit tests. It's a test that depends on code in the assembly under test and nothing else.
* L1 tests might require assembly plus SQL or the file system.
* L2 tests are functional tests run against testable service deployments. It's a functional test category that requires a service deployment but may have critical service dependencies stubbed out somehow.
* L3 tests are a restricted class of integration tests that run against production. They require a complete product deployment.
