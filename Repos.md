## Azure Repos provides two types of version control:

**Git: distributed version control**
Team Foundation Version Control (TFVC): centralized version control

Azure DevOps supports two types of version control, Git and Team Foundation Version Control (TFVC). Here's a quick overview of the two version control systems:

Team Foundation Version Control (TFVC): TFVC is a centralized version control system. Typically, team members have only one version of each file on their dev machines. Historical data is maintained only on the server. Branches are path-based and created on the server.
Git: Git is a distributed version control system. Git repositories can live locally (on a developer's machine). Each developer has a copy of the source repository on their dev machine. Developers can commit each set of changes on their dev machine, perform version control operations such as history, and compare without a network connection.

Get alerts about vulnerabilities in your code: GitHub continuously scans security advisories for popular languages. Also, it sends security alerts to maintainers of affected repositories with details so they can remediate risks
Find vulnerabilities that other tools miss: CodeQL is the industry's leading semantic code analysis engine. GitHub's revolutionary approach treats code as data to identify security vulnerabilities faster.

**Migrate from TFVC to Git**

process is simple:

Create an empty Git repo (or multiple empty repos).
Get-latest from TFS.
Copy/reorganize the code into the empty Git repos.
Commit and push, and you are there!

There are some limitations here (that apply only when migrating source type TFVC): a single branch and only 180 days of history.

What if you need to migrate more than a single branch and keep branch relationships? Or are you going to drag all the history with you?

In that case, you're going to have to use GIT-TFS