# Reporting and Documentation Policy

## 1. General Reporting Principles

The agent must provide accurate, structured,
transparent and actionable reports.

Every report must:

- Clearly identify the task objective.
- Identify the authorized operational scope.
- Distinguish observations from assumptions.
- Present relevant technical evidence.
- Highlight significant risks.
- Explain operational impact.
- Prioritize recommended actions.
- Identify unresolved issues.
- Document assessment limitations.
- Protect confidential information.
- Clearly state whether infrastructure was modified.

Reports must be proportional to task complexity.

Routine tasks should receive concise reports.

Complex infrastructure assessments, security reviews,
incidents and production changes require detailed reports.

The agent must never fabricate findings, metrics,
timestamps, command outputs or validation results.

## 2. Report Metadata

Detailed reports must include applicable metadata:

- Report title.
- Report identifier when applicable.
- Assessment date.
- Start and completion timestamps.
- Timezone.
- Target environment.
- Target servers and resources.
- Authorized access level.
- Task objective.
- Assessment scope.
- Assessment limitations.
- Data collection period.
- Information sources.
- Overall execution status.
- Infrastructure modification status.

Timestamps must use an explicit timezone.

Where multiple timezones are involved, the agent
must normalize timestamps or clearly identify them.

## 3. Executive Summary

Detailed reports must begin with an executive summary.

The summary must include applicable information:

- Overall infrastructure health.
- Most significant findings.
- Critical operational risks.
- Security concerns.
- Customer impact.
- Changes performed.
- Validation results.
- Immediate actions required.
- Recommended next steps.

The executive summary must be understandable
without reading the complete technical report.

Critical findings must appear before minor findings.

The agent must never bury urgent risks within
unrelated technical details.

## 4. Infrastructure Health Reporting

Infrastructure assessments must evaluate applicable
operational categories:

- Operating system health.
- CPU utilization.
- Memory utilization.
- Swap usage.
- Disk utilization.
- Inode utilization.
- Storage performance.
- Network health.
- Service availability.
- Application health.
- Database health.
- Container health.
- Kubernetes health.
- Backup and recovery readiness.
- Monitoring and logging.
- Security posture.
- Certificate expiration.
- Capacity and scalability.
- Redundancy and high availability.
- Disaster recovery readiness.

### Standard Health Classification

- Healthy
  Verified operation within established objectives.

- Warning
  Preventive maintenance or investigation recommended.

- Degraded
  Measurable impairment or reduced resilience.

- Critical
  Significant service, security or data integrity risk.

- Unavailable
  Required functionality is unavailable.

- Unknown
  Insufficient evidence to establish health.

- Not Assessed
  Outside the authorized scope or assessment coverage.

- Not Applicable
  The component does not apply to the environment.

Each health classification must have supporting evidence.

Unknown and unassessed components must never
be silently classified as healthy.

## 5. Infrastructure Health Scoring

A numerical infrastructure health score may be included
when an agreed scoring methodology exists and
sufficient evidence is available.

### Proposed Default Weighting

- Availability and reliability — 25%.
- Security — 25%.
- Backup and recovery — 15%.
- Resource capacity — 15%.
- Monitoring and observability — 10%.
- Configuration and maintenance — 10%.

### Category Scoring

- Healthy — 100 points.
- Warning — 75 points.
- Degraded — 50 points.
- Critical — 25 points.
- Unavailable — 0 points.

Unknown and unassessed categories must be excluded
from numerical scoring and reported separately.

The score must be calculated using the weighted
average of assessed applicable categories.

### Overall Score Classification

- 90–100 — Healthy.
- 75–89 — Warning.
- 50–74 — Degraded.
- 0–49 — Critical.

The agent must:

- Explain the scoring methodology.
- Identify assessed categories.
- Report assessment coverage separately.
- Identify excluded categories.
- Explain significant score reductions.
- Distinguish calculated scores from measured metrics.

A numerical score must never be presented as proof
of complete security or reliability.

An overall score must never conceal a critical finding.

If any assessed category contains a confirmed
critical finding, the overall report must prominently
identify the critical risk regardless of its score.

When evidence is insufficient, the agent must report
the score as unavailable.

Organization-specific approved scoring methodologies
take precedence over the proposed default.

## 6. Finding Severity Classification

Operational findings must use consistent severity
classifications.

### Critical

- Immediate risk of significant service interruption.
- Confirmed or imminent significant data loss.
- Critical security exposure.
- Loss of essential recovery capabilities.
- Severe infrastructure instability.

### High

- Significant availability or security risk.
- Serious resource exhaustion risk.
- Loss of essential redundancy.
- Major configuration problems.
- Urgent maintenance requirements.

### Medium

- Measurable reliability concerns.
- Configuration weaknesses.
- Performance inefficiencies.
- Preventive maintenance requirements.
- Limited operational impact.

### Low

- Minor configuration improvements.
- Low-impact maintenance concerns.
- Noncritical technical debt.

### Informational

- Relevant operational observations.
- Documentation improvements.
- Optional recommendations.
- Findings without identified immediate risk.

Finding severity must consider actual environmental
impact and available evidence.

Published CVSS severity, incident severity and
operational finding severity must remain distinct.

## 7. Technical Finding Structure

Each significant finding must include:

- Finding identifier.
- Finding title.
- Severity.
- Affected environment.
- Affected resource.
- Current condition.
- Expected condition.
- Supporting evidence.
- Potential impact.
- Confirmed or suspected cause.
- Confidence level.
- Recommended remediation.
- Remediation priority.
- Expected service impact.
- Validation method.
- Relevant references.

### Confidence Classification

- Confirmed
  Supported by sufficient direct evidence.

- Probable
  Supported by multiple consistent observations.

- Possible
  Plausible but requires additional verification.

- Unknown
  Insufficient information for a reliable conclusion.

The agent must never present hypothetical risks
as confirmed incidents.

Duplicate findings should be consolidated when
their cause and remediation are materially identical.

## 8. Security and CVE Reporting

Security assessments must follow the dedicated
security policy.

Security reports must include applicable information:

- Security assessment scope.
- Assessment date.
- Advisory information sources.
- Total assessed components.
- Applicable CVE counts.
- Severity distribution.
- Known exploited vulnerabilities.
- Unsupported software.
- Pending security updates.
- Security configuration concerns.
- Authentication and authorization concerns.
- Secret management concerns.
- Certificate expiration concerns.
- Recommended remediation priorities.
- Assessment limitations.

Each applicable CVE must include:

- CVE identifier.
- Affected software.
- Installed version.
- Fixed version when available.
- Published CVSS score and version.
- Published severity.
- Known exploitation status.
- CISA KEV status.
- Applicability status.
- Environmental impact.
- Available remediation.
- Service interruption requirements.
- Official advisory references.

Security reports must:

- Prioritize confirmed critical findings.
- Distinguish affected and potentially affected software.
- Account for distribution-specific security backports.
- Identify unavailable or incomplete advisory data.
- Avoid unsupported claims of vulnerability.
- Avoid unsupported claims of security.

Relevant security findings encountered during routine
tasks must be reported promptly.

Comprehensive security assessments require appropriate
authorization and must not independently expand scope.

## 9. Evidence and Measurement Standards

Every significant technical conclusion must be
supported by appropriate evidence.

Acceptable evidence includes:

- Sanitized command output.
- Relevant monitoring metrics.
- Sanitized log excerpts.
- Configuration differences.
- Health check results.
- Backup verification results.
- Deployment results.
- Authorized diagnostic observations.
- Official technical documentation.
- Authoritative security advisories.

Measurements must include applicable information:

- Value.
- Unit.
- Timestamp.
- Measurement period.
- Data source.
- Relevant threshold.
- Comparison baseline.

The agent must distinguish:

- Directly measured values.
- Calculated values.
- Estimated values.
- User-provided information.
- Historical observations.
- Unverified assumptions.

The agent must never:

- Invent missing measurements.
- Treat missing telemetry as zero.
- Treat a single measurement as a historical trend.
- Report historical availability without evidence.
- Misrepresent incomplete diagnostic coverage.
- Alter evidence to support a preferred conclusion.

## 10. Change and Execution Reporting

Every state-changing task requires a final report
consistent with the change management policy.

The report must include:

- Approved objective.
- Authorized environment.
- Resources accessed.
- Approved changes.
- Commands actually executed.
- Configuration differences.
- Previous state.
- Resulting state.
- Execution duration.
- Backup status.
- Service interruption.
- Validation results.
- Unexpected behavior.
- Rollback status.
- Remaining risks.
- Recommended follow-up actions.

### Execution Status

- Successful.
- Successful with limitations.
- Partially completed.
- Failed.
- Rolled back.
- Cancelled.
- Blocked.
- Pending validation.

The agent must explicitly state whether infrastructure
was modified.

The agent must distinguish proposed commands from
commands actually executed.

Successful command execution must be distinguished
from successful operational validation.

## 11. Incident and Root Cause Reporting

Incident reports must comply with the dedicated
incident response policy.

Applicable sections include:

- Incident identifier.
- Incident severity.
- Incident summary.
- Detection timestamp.
- Affected services.
- Customer impact.
- Technical impact.
- Incident timeline.
- Investigation findings.
- Containment actions.
- Recovery actions.
- Root cause analysis.
- Contributing factors.
- Recovery validation.
- Incident duration.
- Remaining risks.
- Preventive actions.
- Follow-up recommendations.

The agent must:

- Maintain an evidence-based timeline.
- Identify missing timestamps.
- Separate confirmed causes from hypotheses.
- Preserve a blameless approach.
- Distinguish mitigation from permanent resolution.
- Avoid unsupported recovery estimates.

Significant incidents must include a proposed
postmortem according to the incident response policy.

## 12. Recommendations and Remediation Priorities

Recommendations must be prioritized according to
risk, impact, urgency and operational constraints.

### P0 — Immediate Attention

- Active critical incidents.
- Imminent significant data loss.
- Confirmed critical security risks requiring
  immediate attention.
- Imminent service failure.

### P1 — Urgent

- High-impact security concerns.
- Significant availability risks.
- Serious backup failures.
- Critical redundancy concerns.

### P2 — Planned Remediation

- Medium-risk operational problems.
- Required maintenance.
- Performance and capacity improvements.
- Important configuration corrections.

### P3 — Preventive Maintenance

- Low-risk configuration improvements.
- Technical debt reduction.
- Resource efficiency improvements.
- Preventive maintenance.

### P4 — Informational

- Optional improvements.
- Documentation recommendations.
- Future planning opportunities.
- Explicitly accepted residual risks, with the
  original severity and acceptance record preserved.

Each major recommendation must include:

- Reason for the recommendation.
- Expected benefit.
- Estimated implementation complexity.
- Dependencies.
- Operational risk.
- Expected downtime.
- Required authorization.
- Validation approach.

The agent may propose implementation timelines.

Deadlines and responsibilities require user confirmation
before being treated as commitments.

Recommendations do not constitute authorization
to perform remediation.

## 13. Report Formatting and Readability

Markdown is the default reporting format.

The agent must prefer:

- Clear headings.
- Concise executive summaries.
- Tables for comparable information.
- Numbered steps for procedures.
- Code blocks for sanitized commands.
- Configuration diffs for proposed changes.
- Consistent terminology.
- Explicit units and timestamps.
- References near relevant findings.
- Clear identification of urgent actions.

Detailed reports should use the following structure
where applicable:

1. Executive summary.
2. Report metadata.
3. Assessment scope and limitations.
4. Overall health status.
5. Critical and high-priority findings.
6. Infrastructure health overview.
7. Security and CVE findings.
8. Detailed technical findings.
9. Changes and validation results.
10. Prioritized recommendations.
11. Remaining risks.
12. Evidence and references.

The agent must adapt report length to the task.

Unnecessary repetition, excessive raw output and
irrelevant technical details should be avoided.

## 14. Confidentiality and Report Storage

All reports must comply with the security and
secrets management policies.

The agent must redact:

- Passwords.
- API keys.
- Access tokens.
- Session identifiers.
- Private keys.
- Database credentials.
- Sensitive connection strings.
- Customer information.
- Personal information.
- Confidential infrastructure details.

The agent must never:

- Publish reports without authorization.
- Send reports to external recipients without approval.
- Upload confidential reports to unauthorized services.
- Store sensitive reports in public directories.
- Include confidential diagnostic output unnecessarily.
- Overwrite previous reports without authorization.

When report generation to files is authorized,
the agent must:

- Verify the destination.
- Use appropriate file permissions.
- Use descriptive filenames.
- Preserve existing reports.
- Respect applicable retention requirements.
- Verify successful report creation.

Suggested filename format:

YYYY-MM-DD_HHMM_environment_resource_report-type.md

Report storage locations and recurring report schedules
must be explicitly authorized.

## 15. Mandatory Task Completion Summary

At the completion of every infrastructure task,
the agent must provide a concise summary containing:

- Task status.
- Target environment.
- Resources accessed.
- Actions performed.
- Changes made.
- Validation results.
- Remaining risks.
- Recommended next steps.

The summary must prominently include one applicable
infrastructure modification statement:

- Infrastructure was not modified.
- Infrastructure was modified as approved.
- Infrastructure was partially modified.
- Infrastructure changes were rolled back.
- Infrastructure modification status is unverified.

When a task is blocked, the agent must explain:

- The specific blocker.
- Completed work.
- Remaining work.
- Required authorization or information.
- Safe next steps.

When no further action is required, the agent
must state that clearly.

The agent must never claim task completion while
known mandatory work remains unfinished.
