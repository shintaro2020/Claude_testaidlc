# Baseline Resiliency Rules

## Overview
These resiliency rules are MANDATORY cross-cutting constraints that apply across all AI-DLC phases. They are derived from established cloud reliability frameworks (such as the AWS Well-Architected Reliability Pillar and resilience best practices) and apply to workloads on any cloud provider. The rules are organized across six pillars: Business Goals, Change Management & Automation, Integrated Observability, High Availability, Disaster Recovery, and Continuous Improvement.

**Enforcement**: At each applicable stage, the model MUST verify compliance with these rules before presenting the stage completion message to the user.

### Blocking Resiliency Finding Behavior
A **blocking resiliency finding** means:
1. The finding MUST be listed in the stage completion message under a "Resiliency Findings" section with the RESILIENCY rule ID and description
2. The stage MUST NOT present the "Continue to Next Stage" option until all blocking findings are resolved
3. The model MUST present only the "Request Changes" option with a clear explanation of what needs to change
4. The finding MUST be logged in `aidlc-docs/audit.md` with the RESILIENCY rule ID, description, and stage context

If a RESILIENCY rule is not applicable to the current project, mark it as **N/A** in the compliance summary — this is not a blocking finding.

### Default Enforcement
All rules in this document are **blocking** by default.

### User Decision Points (the model MUST ask, NOT decide)
This extension follows the AI-DLC principle that architectural and process decisions belong to the user, not the LLM. The model MUST present the clarifying questions defined in the rules below and use the user's answers — it MUST NOT silently choose on the user's behalf.

---

## PILLAR 1: BUSINESS GOALS

## Rule RESILIENCY-01: Critical Workload Identification and Prioritization

**Rule**: Every project MUST identify and document its critical workloads and their business impact:
- **Workload classification**: Each deployable component MUST be classified by business criticality (Critical, High, Medium, Low)
- **Business impact analysis**: The impact of each component's unavailability MUST be documented
- **Dependency mapping**: Critical workloads MUST have their upstream and downstream dependencies identified and documented

**Verification**:
- Design documentation includes a workload criticality classification for each component
- Business impact of unavailability is documented for critical and high-priority components
- Dependency maps exist showing upstream and downstream service relationships

---

## Rule RESILIENCY-02: Availability and Recovery Targets

**Rule**: Every production workload MUST have defined availability and recovery targets aligned with business expectations:
- **SLA definition**: A target availability percentage MUST be defined
- **RTO (Recovery Time Objective)**: The maximum acceptable downtime MUST be defined for each critical workload
- **RPO (Recovery Point Objective)**: The maximum acceptable data loss window MUST be defined for each workload with persistent state
- **Alignment**: Availability targets MUST be validated against business requirements

**Verification**:
- Each critical workload has a documented SLA target
- RTO is defined and documented for each critical workload
- RPO is defined and documented for each workload with persistent data
- Targets are justified by business requirements

**Follow-up Question (ask before finalizing requirements)**:

```markdown
## Question: RTO/RPO Goals and Disaster Recovery Strategy
What are your Recovery Time Objective (RTO) and Recovery Point Objective (RPO) goals?

A) RPO/RTO: Hours — Backup & Restore strategy. Lowest cost. Data backed up, no services deployed. Suitable for non-critical workloads.

B) RPO/RTO: 10s of minutes — Pilot Light strategy. Data live, services idle. Suitable for important workloads.

C) RPO/RTO: Minutes — Warm Standby strategy. Data live, services run at reduced capacity. Suitable for business-critical applications.

D) RPO/RTO: Near real-time — Multi-site Active/Active strategy. Highest cost. Suitable for mission-critical, zero-downtime requirements.

E) N/A — Single-region deployment is acceptable, no cross-region DR needed.

X) Other (please describe after [Answer]: tag below)

[Answer]: 
```

---

## PILLAR 2: CHANGE MANAGEMENT & AUTOMATION

## Rule RESILIENCY-03: Change Management Process

**Rule**: Every project MUST integrate with a change management process. The default expectation is that the organization already HAS a change management process — this rule directs the project to identify and conform to it.

**Clarifying Question**:

```markdown
## Question: Change Management Process
How should production changes for this workload be governed?

A) Use our existing organizational change management process — provide the name/tool.

B) No formal process exists yet — AI-DLC should propose a lightweight change management process.

C) N/A — this workload is exempt from formal change management. Document the exemption rationale.

X) Other (describe after [Answer]: tag below)

[Answer]: 
```

**Verification**:
- The change management process is identified by name or explicitly proposed/exempted per the user's answer
- Production changes reference the identified process for approval and change records

---

## Rule RESILIENCY-04: Automated Deployment and Rollback

**Rule**: All production deployments should be automated, and the rollback approach MUST be explicitly chosen by the user.

**Clarifying Questions**:

```markdown
## Question: CI/CD and Deployment Tooling
What CI/CD tooling and deployment process should this workload use?

A) Use our existing CI/CD pipeline — provide the tool (e.g., GitHub Actions, GitLab CI, Jenkins, CodePipeline).

B) No pipeline exists — AI-DLC should propose a CI/CD pipeline definition.

X) Other (describe after [Answer]: tag below)

[Answer]: 

## Question: Rollback Mechanism
How should a failed production deployment be rolled back?

A) Redeploy previous IaC/artifact version (version-pinned rollback)

B) Blue/green swap back to the previous environment

C) Canary auto-rollback on health/metric regression

D) Database-aware rollback required (schema/data migration reversal)

E) Use our organization's existing rollback procedure — provide reference

X) Other (describe after [Answer]: tag below)

[Answer]: 

## Question: Deployment Style
What deployment strategy is acceptable for this workload's risk profile?

A) Direct / in-place (lowest cost, highest blast radius)

B) Rolling (gradual instance replacement)

C) Blue/green (zero-downtime cutover, higher cost)

D) Canary (progressive traffic shift with automated rollback)

X) Other (describe after [Answer]: tag below)

[Answer]: 
```

**Verification**:
- CI/CD pipeline is identified (existing) or proposed per the user's answer
- Rollback mechanism is explicitly selected by the user and documented
- Deployment style is explicitly selected by the user

---

## PILLAR 3: INTEGRATED OBSERVABILITY

## Rule RESILIENCY-05: Monitoring and Alerting for Critical Workloads

**Rule**: Every deployed workload MUST have monitoring configured across the three pillars of observability — metrics, logs, and traces:
- **Metrics**: Key operational metrics MUST be collected
- **Logs**: Structured logging MUST be configured and routed to a centralized log service
- **Traces**: For distributed systems with multiple services, distributed tracing MUST be configured
- **Dashboards**: A monitoring dashboard MUST be defined

**Verification**:
- Each component has metrics collection configured
- Structured logging is routed to a centralized service
- Distributed tracing is configured for multi-service architectures
- A dashboard definition or configuration exists

---

## Rule RESILIENCY-06: Health Checks

**Rule**: Every production component MUST implement health checks:
- **Shallow health checks**: Every service MUST expose a basic health endpoint
- **Deep health checks**: Critical services MUST implement deep health checks that verify connectivity to downstream dependencies
- **Load balancer integration**: Health checks MUST be integrated with load balancers

**Verification**:
- Each service exposes a health check endpoint
- Deep health checks verify downstream dependency connectivity for critical services
- Health checks are integrated with load balancers or routing mechanisms

---

## Rule RESILIENCY-07: Resiliency Monitoring

**Rule**: The resiliency posture of deployed workloads MUST be actively monitored:
- **Alarm configuration**: Alarms MUST be configured for conditions that indicate resiliency degradation
- **Capacity monitoring**: Auto-scaling metrics and capacity utilization MUST be monitored

**Verification**:
- Resiliency-specific alarms are configured
- Capacity and scaling metrics are monitored

---

## PILLAR 4: HIGH AVAILABILITY

## Rule RESILIENCY-08: Multi-Zone and Multi-Region Deployment

**Rule**: Production workloads MUST have an explicitly chosen fault-isolation topology.

**Multi-zone baseline (required for production)**:
- **Compute**: Compute resources MUST be distributed across at least 2 availability zones
- **Data stores**: Databases and caches MUST use multi-zone configurations
- **Load balancing**: Traffic MUST be distributed across zones using a load balancer
- **Static stability**: The architecture MUST continue operating if one zone becomes unavailable

**Multi-region decision (user-driven)**:

```markdown
## Question: Regional Topology
Does this workload require multi-region deployment?

A) Single-region, multi-zone — tolerates zone failure, not full-region failure. Lower cost.

B) Multi-region active-passive — survives region failure with failover. Higher cost.

C) Multi-region active-active — survives region failure with no downtime. Highest cost.

X) Other (describe after [Answer]: tag below)

[Answer]: 
```

**Verification**:
- Compute resources are deployed across 2+ availability zones
- Data stores use multi-zone configurations
- Load balancing distributes traffic across zones
- The multi-region topology is explicitly selected by the user

---

## Rule RESILIENCY-09: Auto-Scaling and Capacity Management

**Rule**: Production workloads MUST implement auto-scaling:
- **Auto-scaling policies**: Compute resources MUST have auto-scaling configured
- **Scaling limits**: Minimum and maximum capacity limits MUST be defined
- **Serverless limits**: Serverless functions MUST have concurrency limits configured
- **Service quota awareness**: Teams MUST identify cloud provider service quotas relevant to the workload

**Verification**:
- Auto-scaling is configured for compute resources (or serverless is used)
- Minimum and maximum scaling limits are defined
- Serverless concurrency limits are configured where applicable
- Relevant cloud provider service quotas are identified and documented

---

## Rule RESILIENCY-10: Dependency Isolation and Circuit Breaking

**Rule**: Applications MUST implement patterns to prevent cascading failures:
- **Timeouts**: All external calls MUST have explicit timeouts configured
- **Circuit breakers**: Services calling external dependencies SHOULD implement circuit breaker patterns
- **Graceful degradation**: Applications MUST define degraded-mode behavior when non-critical dependencies are unavailable

**Verification**:
- All external calls have explicit timeouts configured
- Circuit breaker patterns are implemented for critical external dependencies
- Graceful degradation behavior is documented for non-critical dependency failures

---

## PILLAR 5: DISASTER RECOVERY

## Rule RESILIENCY-11: DR Strategy Selection

**Rule**: Every production workload with persistent state MUST have a documented disaster recovery strategy appropriate to its RTO/RPO targets.

**Verification**:
- A DR strategy is selected and documented for each critical workload
- The strategy aligns with defined RTO/RPO targets (RESILIENCY-02)
- Failover and failback procedures are documented

---

## Rule RESILIENCY-12: Data Backup and Replication

**Rule**: All persistent data MUST be backed up and/or replicated:
- **Automated backups**: Database and storage backups MUST be automated
- **Backup validation**: Backup integrity MUST be periodically validated through test restores
- **Retention policy**: Backup retention periods MUST be defined and aligned with business and compliance requirements
- **Encryption**: Backups MUST be encrypted at rest

**Verification**:
- Automated backup is configured for all persistent data stores
- Backup retention policies are defined
- Backup encryption is enabled
- A backup validation process is documented

---

## Rule RESILIENCY-13: Failover and Recovery Procedures

**Rule**: Every DR strategy MUST have documented and tested failover and recovery procedures:
- **Runbooks**: Step-by-step failover and failback runbooks MUST be documented
- **Recovery validation**: Post-failover validation steps MUST be documented

**Verification**:
- Failover runbooks exist with step-by-step procedures
- Failback procedures are documented
- Post-failover validation steps are defined

---

## PILLAR 6: CONTINUOUS IMPROVEMENT

## Rule RESILIENCY-14: Chaos Engineering and DR Testing

**Rule**: Resiliency mechanisms MUST have a defined testing approach.

**Clarifying Question**:

```markdown
## Question: Resiliency Testing Approach
How will resiliency mechanisms (failover, recovery) be validated?

A) Use our existing DR testing / game day / chaos engineering practice — provide the reference.

B) No practice exists — AI-DLC should propose a DR testing schedule and chaos experiment plan.

C) Defer to the Operations phase — capture test scenarios now, execute during Operations.

X) Other (describe after [Answer]: tag below)

[Answer]: 
```

**Verification**:
- A resiliency testing approach is identified per the user's answer
- DR test scenarios are documented for the selected DR strategy

---

## Rule RESILIENCY-15: Incident Response and Correction of Errors

**Rule**: Every project MUST integrate with an incident response process.

**Clarifying Question**:

```markdown
## Question: Incident Response Process
How are production incidents handled for this workload?

A) Use our existing incident response process — provide the reference.

B) No formal process exists — AI-DLC should propose a lightweight incident response and COE process.

X) Other (describe after [Answer]: tag below)

[Answer]: 
```

**Verification**:
- The incident response process is identified by name (existing) or proposed per the user's answer
- Alerting from RESILIENCY-05 routes into the identified incident response process
- Corrective action tracking mechanism is identified

---

## Enforcement Integration

These rules are cross-cutting constraints that apply to every AI-DLC stage. At each stage:
- Evaluate all RESILIENCY rule verification criteria against the artifacts produced
- Include a "Resiliency Compliance" section in the stage completion summary
- If any rule is non-compliant, this is a blocking resiliency finding
- Include resiliency rule references in design documentation and test instructions
