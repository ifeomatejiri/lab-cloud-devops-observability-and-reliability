# Cloud & DevOps: Observability and Reliability on Azure

Hands-on project from SKILL.SCH CloudLabs.


## Project overview

This hands-on project explores how to monitor Azure resources and applications, investigate performance issues, optimise cloud resources, measure reliability, and configure useful alerts.

The project is organised into six modules. Each module contains learning notes and practical instructions. Practical results, screenshots, and environment-specific values should be added only after the exercises have actually been completed.

## Learning objectives

By completing this project, you should be able to:

1. Choose an appropriate Azure monitoring and health service for a given question.
2. Explain logs, metrics, traces, and the four golden signals.
3. Create a Log Analytics workspace, send supported diagnostic data to it, and query data with Kusto Query Language (KQL).
4. Review Azure Advisor recommendations and evaluate them before making changes.
5. Define SLIs and SLOs and calculate an error budget.
6. Create an alert based on user impact and test its behaviour.

## Modules

| Module | Topic | Evidence to add after completing it |
|---|---|---|
| 1 | Azure monitoring tools | Notes and a comparison of the services |
| 2 | Observability | Examples of logs, metrics, traces, and golden signals |
| 3 | Log Analytics and KQL | Workspace details, diagnostic setting, query results |
| 4 | Azure Advisor | Reviewed recommendations and a documented decision |
| 5 | SLI, SLO, and error budgets | Worked calculations and interpretation |
| 6 | Azure alerts | Alert rule configuration and test/validation evidence |

## Suggested repository structure

```text
.
├── README.md
├── module-1-azure-monitoring/
│   └── README.md
├── module-2-observability/
│   └── README.md
├── module-3-log-analytics/
│   └── README.md
├── module-4-azure-advisor/
│   └── README.md
├── module-5-sli-slo-error-budget/
│   └── README.md
├── module-6-azure-alerts/
│   └── README.md
└── screenshots/
```

## Important: lab safety and cost

- Azure resources may incur charges. Check pricing and your subscription budget before creating resources.
- Use a resource group and region that you are authorised to use.
- Reuse an existing workspace only if it is suitable for this lab and you understand its retention and data settings.
- Do not paste passwords, access tokens, client secrets, connection strings, or other credentials into this repository.
- Use placeholders such as `<resource-group>` in documentation. Replace them in your terminal with your own verified values.
- Diagnostic settings send only the categories you select. They do not automatically send every kind of telemetry.
- Delete lab resources only after confirming that they are not needed by another project.

## How to use this project

1. Read the module notes.
2. Complete the practical exercise in your own Azure environment.
3. Record the actual commands and results.
4. Add screenshots that show genuine results, with sensitive information hidden.
5. Update the module's completion checklist.
6. Commit and push the work to GitHub.

## Project status

- [ ] Module 1 completed
- [ ] Module 2 completed
- [ ] Module 3 completed
- [ ] Module 4 completed
- [ ] Module 5 completed
- [ ] Module 6 completed

## Final reflection

Complete this section after all six modules. Summarise what you built, what you investigated, what you learned, any issues you encountered, and how you would apply these skills in a production environment.
