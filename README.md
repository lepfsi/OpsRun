# OpsRun

> **From detection to resolution — automate your incident response with executable runbooks.**

OpsRun is the **Automate** layer of the DailyOps ecosystem. It provides runbook automation, workflow orchestration, and incident response capabilities.

## Status

🚧 **Phase 2 (6-12 months)** — In Development

## Features

- Runbook as Code (YAML/Markdown)
- Workflow orchestration (DAG, parallel execution)
- 50+ integrations (Slack, PagerDuty, Jira, Ansible, K8s, etc.)
- Simulation mode for testing
- Auto-documentation of executions
- Approval workflows for sensitive actions

## Architecture

```
Triggers → Workflow Engine → Executor → Integrations
              ↓
         Audit Trail
```

## Integration with DailyOps

- OpsInsight: Auto-triggering from alerts
- OpsVault: Secret injection during execution
- OpsGate: Action validation (DLP)
- OpsFin: Incident cost calculation
- OpsDrift: Auto-remediation
- OpsDoc: Postmortem generation

## License

Proprietary — DailyOps. All rights reserved.
