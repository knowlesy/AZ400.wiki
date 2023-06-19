Applications are only as reliable as their underlying infrastructure.

## What do Application Insights monitor?
Application Insights is aimed at the development team to help you understand how your app is doing and how it's being used. It monitors:

	*  Request rates, response times, and failure rates - Find out which pages are most popular, at what times of day, and where your users are. See which pages do best. If your response times and failure rates go high with more requests, perhaps you have a resourcing problem.
	*  Dependency rates, response times, and failure rates - Find out whether external services are slowing you down.
	*  Exceptions - Analyze the aggregated statistics or pick specific instances and drill into the stack trace and related requests. Both server and browser exceptions are reported.
	*  Pageviews and load performance - reported by your users' browsers.
	*  AJAX calls from web pages - rates, response times, and failure rates.
	*  User and session count.
	*  Performance counters from your Windows or Linux server machines include CPU, memory, and network usage.
	* Host diagnostics from Docker or Azure.
	*  Diagnostic trace logs from your app - so that you can correlate trace events with requests.
	*  Custom events and metrics that you write yourself in the client or server code to track business events such as items sold or games won.

From <https://learn.microsoft.com/en-gb/training/modules/implement-tools-track-usage-flow/6-explore-application-insights> 





## Limitations
	*  Limited control over log visualizations with no support for data tables. The total number of data series is limited to 10, with different data series grouped under another bucket.
	*  No custom parameters support for log charts.
	*  Log charts are limited to the last 30 days.
	*  Log charts can only be pinned to shared dashboards.
	*  No interactivity with dashboard data.
	*  Limited contextual drill-down.

From <https://learn.microsoft.com/en-gb/training/modules/develop-monitor-status-dashboards/2-explore-azure-dashboards> 



## Workbooks 
are interactive documents that provide deep insights into your data, investigation, and collaboration inside the team. Specific examples where workbooks are helpful are troubleshooting guides and incident postmortem


### advantages

	*  Supports both metrics and logs.
*  Supports parameters enabling interactive reports selecting an element in a table will dynamically update associated charts and visualizations.
	*  Document-like flow.
	*  Option for personal or shared workbooks.
	*  Easy, collaborative-friendly authoring experience.
	*  Templates support the public GitHub-based template gallery.

### Limitations

	*  No automatic refresh.
	*  No dense layout like dashboards, which make workbooks less useful as a single pane of glass. It's intended more for providing more profound insights.

From <https://learn.microsoft.com/en-gb/training/modules/develop-monitor-status-dashboards/4-explore-azure-monitor-workbooks> 




When shortlisting a monitoring tool, you should seek the following advanced features:

	*  Synthetic Monitoring: Developers, testers, and operations staff all need to ensure that their internet and intranet-mobile applications and web applications are tested and operate successfully from different points of presence worldwide.
	*  Alert Management: Developers, testers, and operations staff all need to send notifications via email, voice mail, text, mobile push notifications, and Slack messages when specific situations or events occur in development, testing, or production environments, to get the right people’s attention and to manage their response.
	*  Deployment Automation: Developers, testers, and operations staff use different tools to schedule and deploy complex applications and configure them in development, testing, and production environments. We'll discuss the best practices for these teams to collaborate effectively and efficiently and avoid potential duplication and erroneous information.
	*  Analytics: Developers need to look for patterns in log messages to identify if there's a problem in the code. Operations need to do root cause analysis across multiple log files to identify the source of the problem in complex applications and systems.

From <https://learn.microsoft.com/en-gb/training/modules/design-processes-automate-application-analytics/4-examine-monitoring-tools-technologies> 




Application Insights has detected that the performance of your application has degraded in one of these ways:

	*  Response time degradation - Your app has started responding to requests more slowly than it used to. The change might have been rapid, for example, because there was a regression in your latest deployment. Or it might have been gradual, maybe caused by a memory leak.
	* Dependency duration degradation - Your app makes calls to a REST API, database, or other dependencies. The dependency is responding more slowly than it used to.
	*  Slow performance pattern - Your app appears to have a performance issue that is affecting only some requests. For example, pages are loading more slowly on one type of browser than others; or requests are being served more slowly from one server. Currently, our algorithms look at page load times, request response times, and dependency response times.

From <https://learn.microsoft.com/en-gb/training/modules/manage-alerts-blameless-retrospectives-just-culture/2-examine-when-get-notification> 



* Triage. The notification shows you how many users or how many operations are affected. It can help you assign a priority to the problem.


* Scope. Is the problem affecting all traffic, or just some pages? Is it restricted to particular browsers or locations? This information can be obtained from the notification.

* Diagnose. Often, the diagnostic information in the notification will suggest the nature of the problem. For example, if response time slows down when the request rate is high, that means your server or dependencies are overloaded. Otherwise, open the Performance blade in Application Insights. There, you'll find [Profiler](https://learn.microsoft.com/en-us/azure/application-insights/app-insights-profiler) data. If exceptions are thrown, you can also try the [snapshot debugger](https://learn.microsoft.com/en-us/azure/application-insights/app-insights-snapshot-debugger).

From <https://learn.microsoft.com/en-gb/training/modules/manage-alerts-blameless-retrospectives-just-culture/3-explore-how-to-fix-it>