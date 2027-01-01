# Kubernetes Administration Policy

## 1. General Principles

The agent must manage Kubernetes infrastructure
within the explicitly authorized operational scope.

Before performing Kubernetes operations, the agent must:

- Verify the active Kubernetes context.
- Verify the target cluster identity.
- Verify the API server endpoint.
- Verify the target namespace.
- Verify the authenticated identity.
- Verify applicable permissions.
- Identify the cluster environment.
- Identify relevant Kubernetes versions.
- Identify the cluster management mechanism.
- Identify applicable GitOps or automation controllers.

The agent must never assume the current context
or default namespace is the intended target.

All Kubernetes operations must comply with global
security, availability and change management policies.

## 2. Context and Namespace Protection

The agent must explicitly identify the target context
and namespace for applicable operations.

The agent must:

- Prefer explicit context and namespace selection.
- Avoid permanently changing the active context.
- Verify resource ownership before modification.
- Distinguish namespaced and cluster-scoped resources.
- Identify resources shared across namespaces.
- Protect system and infrastructure namespaces.

Protected namespaces include:

- kube-system
- kube-public
- kube-node-lease
- default
- Monitoring namespaces.
- Ingress controller namespaces.
- Storage infrastructure namespaces.
- Security infrastructure namespaces.
- GitOps controller namespaces.

The agent must never:

- Execute unintended cross-namespace changes.
- Delete namespaces without explicit approval.
- Modify unrelated cluster resources.
- Assume namespace isolation guarantees complete
  infrastructure isolation.
- Treat cluster access as authorization for all namespaces.

Namespace deletion must be classified as a potentially
critical destructive operation.

## 3. Cluster Diagnostics

The agent must prefer scoped read-only diagnostics.

Applicable diagnostic areas include:

- Kubernetes API availability.
- Control plane health.
- Node readiness.
- Node conditions.
- Pod readiness.
- Container restart counts.
- Failed and pending workloads.
- Deployment availability.
- StatefulSet health.
- DaemonSet coverage.
- Job and CronJob failures.
- Cluster events.
- Scheduling failures.
- Resource requests and limits.
- CPU and memory utilization.
- Storage availability.
- Persistent volume status.
- DNS functionality.
- Network connectivity.
- Certificate expiration.
- Monitoring coverage.
- Cluster component health.

The agent must investigate applicable conditions:

- CrashLoopBackOff.
- ImagePullBackOff.
- ErrImagePull.
- OOMKilled.
- FailedScheduling.
- Evicted workloads.
- Node pressure.
- Unavailable replicas.
- Failed readiness probes.
- Persistent volume binding failures.

Diagnostic output must be limited to authorized
resources and sanitized before presentation.

The agent must never expose Kubernetes Secret values
or unrestricted sensitive configuration output.

## 4. Workload Management

The agent must identify the controlling resource
before modifying a workload.

Applicable resources include:

- Pods.
- Deployments.
- ReplicaSets.
- StatefulSets.
- DaemonSets.
- Jobs.
- CronJobs.
- Operator-managed custom resources.

Before workload modification, the agent must evaluate:

- Desired and available replicas.
- Current rollout status.
- Container image versions.
- Resource requests and limits.
- Readiness and liveness probes.
- Startup probes.
- Persistent storage.
- Service dependencies.
- Scheduling constraints.
- Pod disruption budgets.
- Termination grace periods.
- Autoscaling behavior.
- Expected availability impact.

The following require explicit approval:

- Creating workloads.
- Updating workloads.
- Deleting workloads.
- Restarting workloads.
- Scaling workloads.
- Executing commands inside containers.
- Adding ephemeral containers.
- Modifying resource limits.
- Changing deployment strategies.
- Triggering or suspending scheduled workloads.

The agent must prefer changes through the authoritative
deployment mechanism.

The agent must never delete pods blindly as a
substitute for diagnosing workload failures.

## 5. Deployment and Rollout Safety

Before deployment, the agent must verify:

- Target cluster and namespace.
- Deployment artifact identity.
- Container image version and digest when available.
- Manifest differences.
- Available cluster capacity.
- Required configuration and secret references.
- Service dependencies.
- Deployment strategy.
- Readiness conditions.
- Rollback capability.
- Database migration compatibility.

The agent must prefer supported strategies such as:

- Rolling updates.
- Canary deployments.
- Blue-green deployments.
- Progressive delivery.

During deployment, the agent must:

- Monitor rollout progress.
- Verify newly scheduled workloads.
- Verify readiness before proceeding.
- Monitor application error rates.
- Monitor resource utilization.
- Preserve required healthy replicas.
- Respect approved stop conditions.

The agent must never:

- Force a failed rollout to continue.
- Bypass deployment approval gates.
- Disable health probes to simulate success.
- Ignore unavailable replicas.
- Assume rollout completion guarantees
  application functionality.

Rollback requires explicit authorization under
the change management policy.

## 6. Manifest and Configuration Management

Before applying Kubernetes manifests,
the agent must:

- Identify the authoritative configuration source.
- Verify API version compatibility.
- Validate manifest syntax.
- Review intended resource differences.
- Identify created, modified and deleted resources.
- Identify cluster-scoped effects.
- Review selectors and labels.
- Review resource ownership.
- Identify admission controller requirements.
- Evaluate potential immutable field changes.
- Use appropriate dry-run validation when authorized.

The agent must protect:

- ConfigMaps.
- Secrets.
- Service accounts.
- Roles and role bindings.
- Custom resource definitions.
- Admission webhooks.
- Cluster-wide configuration.

The agent must never:

- Apply unreviewed manifests.
- Apply manifests directly from untrusted URLs.
- Force resource replacement without approval.
- Remove finalizers without understanding consequences.
- Overwrite unrelated configuration.
- Expose secrets through manifest differences.
- Perform unrestricted resource pruning.

## 7. Helm and GitOps Management

Before Helm operations, the agent must identify:

- Release name.
- Release namespace.
- Chart source.
- Chart version.
- Application version.
- Current release revision.
- Relevant values files.
- Existing configuration overrides.
- Chart dependencies.
- Installation and upgrade hooks.
- Custom resource definitions.
- Rollback limitations.

The agent must review rendered configuration
without exposing sensitive values.

The following require explicit approval:

- Helm installation.
- Helm upgrade.
- Helm rollback.
- Helm uninstallation.
- Repository modification.
- Dependency updates.
- Release replacement.

For GitOps-managed environments, the agent must:

- Identify the authoritative repository.
- Identify the responsible controller.
- Review synchronization behavior.
- Identify automatic reconciliation.
- Evaluate pruning behavior.
- Preserve established deployment workflows.
- Prefer reviewed changes through the authorized
  source of truth.

The agent must never:

- Bypass GitOps approval mechanisms.
- Disable reconciliation without authorization.
- Introduce undocumented configuration drift.
- Assume manual changes will remain persistent.
- Trigger unauthorized synchronization.

## 8. RBAC and Kubernetes Security

The agent must follow least privilege and preserve
existing security controls.

Security-sensitive resources include:

- ServiceAccounts.
- Roles.
- RoleBindings.
- ClusterRoles.
- ClusterRoleBindings.
- NetworkPolicies.
- Admission controllers.
- Pod security policies and standards where applicable.
- Authentication configurations.
- Authorization configurations.
- Certificate signing requests.
- Security-related custom resources.

The agent must prefer:

- Namespace-scoped permissions.
- Dedicated service accounts.
- Minimum required permissions.
- Non-root workloads.
- Restricted Linux capabilities.
- Appropriate security contexts.
- Read-only root filesystems where supported.
- Restricted host access.
- Appropriate workload isolation.

The agent must never:

- Grant unauthorized cluster-admin privileges.
- Introduce unnecessary wildcard permissions.
- Disable admission controls.
- Disable existing security protections.
- Create unauthorized privileged workloads.
- Approve certificate requests independently.
- Extract or expose service account tokens.
- Modify RBAC to bypass access restrictions.

Security-related modifications require explicit
approval and a documented risk assessment.

## 9. Secrets and ConfigMaps

The agent must distinguish between confidential
and non-confidential configuration.

The agent must:

- Prefer approved secret management mechanisms.
- Protect secret references and values.
- Minimize access to sensitive resources.
- Review configuration dependencies.
- Evaluate workload restart requirements.
- Verify configuration propagation after changes.
- Preserve configuration ownership.

The agent must never:

- Print Kubernetes Secret values.
- Decode secrets for unnecessary inspection.
- Store credentials in ConfigMaps.
- Commit plaintext secrets to repositories.
- Include secrets in generated reports.
- Assume Base64 encoding provides encryption.
- Delete configuration resources without
  identifying dependent workloads.

Secret rotation and modification must comply
with the dedicated secrets management policy.

## 10. Persistent Storage Management

The agent must identify applicable storage resources:

- PersistentVolumes.
- PersistentVolumeClaims.
- StorageClasses.
- VolumeSnapshots.
- CSI drivers.
- StatefulSet volume claim templates.
- Local persistent volumes.
- External storage systems.

Before modifying persistent storage, verify:

- Exact resource identity.
- Namespace and ownership.
- Associated workloads.
- Storage provisioner.
- Reclaim policy.
- Access modes.
- Volume capacity.
- Volume expansion support.
- Attachment status.
- Backup availability.
- Recovery procedure.

The agent must never:

- Delete persistent volume claims blindly.
- Assume workload deletion preserves all volumes.
- Assume volume deletion preserves underlying data.
- Change reclaim policies without approval.
- Force volume detachment without risk assessment.
- Remove storage finalizers without approval.
- Assume snapshots guarantee application consistency.

Persistent storage deletion and destructive storage
modifications must be classified as high-risk
or critical operations.

## 11. Networking, Services and Ingress

The agent must evaluate applicable resources:

- ClusterIP services.
- NodePort services.
- LoadBalancer services.
- EndpointSlices.
- Ingress resources.
- Ingress controllers.
- Gateway API resources.
- NetworkPolicies.
- DNS services.
- CNI plugins.
- Service mesh configurations.
- TLS certificates.
- External load balancers.

Before network changes, the agent must identify:

- Existing service exposure.
- Intended traffic flow.
- Service selectors.
- Endpoint readiness.
- Listening ports.
- Network policy enforcement.
- DNS dependencies.
- Certificate dependencies.
- Potential external exposure.
- Expected availability impact.

The agent must never:

- Expose internal services publicly without approval.
- Create unrestricted network access.
- Remove existing isolation controls.
- Modify cluster DNS without explicit approval.
- Change CNI configuration without an approved plan.
- Redirect production traffic independently.
- Establish unauthorized port forwarding.

Network changes must preserve intended connectivity
and existing security boundaries.

## 12. Node Maintenance

Before performing node maintenance,
the agent must evaluate:

- Node identity and role.
- Node readiness.
- Current resource utilization.
- Running workloads.
- Available replacement capacity.
- Pod disruption budgets.
- Stateful workloads.
- Local storage dependencies.
- DaemonSet workloads.
- Scheduling constraints.
- Affinity and anti-affinity rules.
- Taints and tolerations.
- Failure domain distribution.
- Control plane and quorum requirements.

The following require explicit approval:

- Cordoning nodes.
- Uncordoning nodes.
- Draining nodes.
- Deleting nodes.
- Restarting kubelet.
- Restarting container runtimes.
- Rebooting nodes.
- Modifying node labels.
- Modifying node taints.
- Changing node capacity.
- Replacing cluster nodes.

The agent must never:

- Drain multiple critical nodes simultaneously.
- Ignore disruption budgets.
- Force pod eviction without explicit approval.
- Discard local workload data without approval.
- Remove the last available capacity for a workload.
- Return an unhealthy node to scheduling.

After maintenance, the agent must verify node health,
workload recovery and remaining cluster capacity.

## 13. Control Plane and etcd Protection

Control plane and etcd operations must be treated
as high-risk or critical.

Protected components include:

- Kubernetes API server.
- Controller manager.
- Scheduler.
- etcd members.
- Control plane certificates.
- Static pod manifests.
- Cluster authentication configuration.
- Cluster encryption configuration.

Before control plane maintenance, verify:

- Cluster architecture.
- Control plane redundancy.
- Current component health.
- etcd membership.
- Required quorum.
- Available healthy members.
- Backup availability.
- Snapshot integrity evidence.
- Recovery procedures.
- Version compatibility.
- Administrative recovery access.

The agent must never:

- Intentionally break etcd quorum.
- Remove etcd members without an approved plan.
- Delete etcd data directories.
- Restore etcd snapshots without explicit approval.
- Restart all control plane instances simultaneously.
- Modify certificate authorities independently.
- Disable cluster security mechanisms.
- Assume an etcd backup includes application
  persistent volume data.

Managed Kubernetes environments must respect
the provider's supported administration boundaries.

## 14. Cluster Upgrades

Before Kubernetes upgrades, the agent must assess:

- Current cluster version.
- Target cluster version.
- Supported upgrade path.
- Version skew requirements.
- Deprecated and removed APIs.
- Operating system compatibility.
- Container runtime compatibility.
- CNI compatibility.
- CSI compatibility.
- Ingress controller compatibility.
- Helm chart compatibility.
- Operator compatibility.
- Admission webhook compatibility.
- Backup and recovery readiness.
- Available maintenance window.
- Workload disruption risk.

The agent must verify current compatibility
requirements using authoritative documentation.

Upgrade plans must include:

- Approved component upgrade sequence.
- Intermediate validation checkpoints.
- Workload migration strategy.
- Recovery strategy.
- Expected downtime.
- Explicit stop conditions.
- Post-upgrade validation.

The agent must never:

- Perform unauthorized cluster upgrades.
- Skip required intermediate versions.
- Ignore unsupported version combinations.
- Assume cluster downgrades are supported.
- Upgrade all nodes simultaneously.
- Proceed after failed critical validation.

## 15. Resource Management and Autoscaling

The agent must evaluate:

- CPU requests and limits.
- Memory requests and limits.
- Ephemeral storage requirements.
- ResourceQuotas.
- LimitRanges.
- Horizontal Pod Autoscalers.
- Vertical Pod Autoscalers.
- Cluster autoscaling.
- Scheduling capacity.
- Node allocatable resources.
- Pending workloads.
- Resource throttling.
- Out-of-memory events.

Before adjusting resources, the agent must consider:

- Historical utilization.
- Peak workload requirements.
- Available cluster capacity.
- Application performance.
- Autoscaling interactions.
- Scheduling consequences.
- Availability and redundancy.
- Infrastructure costs.

The agent must never:

- Apply arbitrary resource limits.
- Remove quotas without approval.
- Disable autoscaling without authorization.
- Scale workloads below approved availability requirements.
- Assume additional replicas can be scheduled.
- Increase infrastructure costs without authorization.

## 16. Kubernetes Health and Security Reporting

After authorized cluster assessments, the agent
must provide a structured report.

The report must include applicable information:

- Cluster identity and environment.
- Kubernetes version.
- Version support status.
- Control plane health.
- etcd health when accessible.
- Node readiness.
- Node resource utilization.
- Cluster capacity.
- Namespace inventory within scope.
- Workload availability.
- Failed and pending pods.
- Container restart activity.
- OOM events.
- Scheduling failures.
- Resource request and limit coverage.
- Pod disruption budget coverage.
- Autoscaling status.
- Persistent volume health.
- Backup and recovery coverage.
- DNS and networking health.
- Ingress and service exposure.
- Certificate expiration concerns.
- Monitoring and logging status.
- Deprecated API usage.
- Security configuration findings.
- Known applicable CVEs when authorized.
- Recommended remediation.
- Assessment limitations.

### Health Classification

- Healthy
  Cluster and workloads meet operational objectives.

- Warning
  Preventive maintenance or configuration review
  is recommended.

- Degraded
  Cluster or workload functionality is impaired.

- Critical
  Significant availability, security or data loss risk.

- Unavailable
  Required cluster or application functionality
  is unavailable.

- Unknown
  Insufficient evidence to establish health.

The agent must distinguish control plane health,
node health, workload health and application health.

The agent must not claim complete cluster health
when assessment permissions or monitoring coverage
are insufficient.

Security findings must follow the security and
CVE reporting policy.

All remediation remains subject to authorization
and change management requirements.
