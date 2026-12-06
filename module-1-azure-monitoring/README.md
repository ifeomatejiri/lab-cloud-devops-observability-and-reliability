# Module 1: Azure Monitoring Tools

## Objective

Choose the appropriate Azure service for monitoring, investigating, or improving an Azure environment.

## What is monitoring?

Monitoring is the ongoing collection and review of information about the health, availability, and performance of applications and infrastructure. It helps an engineer notice unusual behaviour and respond to problems.

## The main tools

| Service | Main purpose | Example question |
|---|---|---|
| Azure Monitor | Azure's central monitoring service for collecting, analysing, and acting on telemetry | What are the CPU trends for this virtual machine? |
| Log Analytics workspaces | Store and analyse log data using Kusto Query Language (KQL) | What errors were recorded during the last hour? |
| Application Insights | Application performance monitoring, including requests, dependencies, failures, and response times | Which application operation is slow or failing? |
| Azure Service Health | Personalised information about Azure service incidents, planned maintenance, and health advisories that may affect your services | Is an Azure service incident affecting my subscription or region? |
| Azure Resource Health | Health status of an individual Azure resource, including availability information | Is this particular virtual machine available? |
| Azure Advisor | Recommendations for improving cost, security, reliability, performance, and operational excellence | Are there resources that may be oversized or underused? |

### Important distinctions

- Azure Monitor is the broader monitoring platform.
- A Log Analytics workspace is a destination and analysis environment for supported log data; it is not a replacement for Azure Monitor.
- Application Insights focuses on application telemetry.
- Service Health concerns Azure service issues that may affect you.
- Resource Health concerns the health of a specific resource.
- Advisor recommends improvements. Review the context and impact before acting on a recommendation.

## Scenario practice

Choose the best starting point for each scenario:

1. A web application has slow requests and failed dependencies: **Application Insights**.
2. You want to query collected resource logs: **Log Analytics**.
3. You suspect a regional Azure service incident: **Azure Service Health**.
4. One virtual machine reports an availability problem: **Azure Resource Health**.
5. You want to investigate CPU utilisation over time: **Azure Monitor metrics**.
6. You want recommendations to reduce unnecessary cloud spend: **Azure Advisor**.

More than one service may be useful during a real incident. These are the best starting points for the questions as written.

## Practical exercise

1. Sign in to the Azure portal.
2. Open Azure Monitor and review the available monitoring areas.
Azure Monitor Overview: Review main menu(Overview,Activity log, Alert, Metrics, Logs, Service health, Workbook, etc) and Insight cards (App, Container, VM, Network Insight) Screenshot 01-Azure-Monitor-Overview.png
3. Open Service Health and review the service issues and health advisories visible for your subscription.
Service Health: Opened Service Issues "No active service issues". Screenshot: 04-Service-Health.png
4. Open Resource Health for a resource you are authorised to inspect.
Resource Health: Inspected and saved screenshot: 05-Resource-Health.png
5. Open Azure Advisor and review its recommendation categories.
Azure Advisor Overview showed 100% Cost score (1 recommendation), 85% Reliability score (4 recommendations on 3 resources). Security & Operation excellence also reviewed. Screenshot: 06-Azure-Advisor.png
6. Record which services you inspected and what you observed. Do not claim a service was healthy unless you checked it.

## Completion checklist

- [x] I can explain the purpose of all six tools.
- [x] I can distinguish Service Health from Resource Health.
- [x] I can explain how Azure Monitor and Log Analytics work together.
- [x] I recorded observations from my own Azure environment.
### Azure Monitor Overview
![Azure Monitor Overview](01-Azure-Monitor-Overview.png)

### Log Analytics
![Log Analytics](02-Log-Analytics.png)

### Application Insights
![Application Insights](03-Application-Insights.png)

### Service Health
![Service Health](04-Service-Health.png)

### Resource Health
![Resource Health](05-Resource-Health.png)

### Azure Advisor
![Azure Advisor Overview](06-Azure-Advisor.png)
![Azure Advisor Recommendations](06-Azure-Advisor-pat1.png)
## Evidence to add

Add screenshots only after completing the exercise. Hide subscription IDs, tenant IDs, email addresses, resource identifiers, and other details you do not want public.

## Key takeaway

Select the Azure tool based on the question you need to answer. In practice, several monitoring services often work together.
