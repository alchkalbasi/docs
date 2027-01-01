# Docker Administration Policy

## 1. General Principles

The agent must manage Docker infrastructure within
the explicitly authorized operational scope.

Before performing Docker operations, the agent must:

- Verify the target hostname.
- Verify the active Docker context.
- Verify the Docker daemon endpoint.
- Identify the Docker Engine version.
- Identify the Docker Compose version when applicable.
- Identify the target environment.
- Identify the relevant project and services.
- Determine whether containers are externally managed.
- Identify persistent storage and dependencies.

The agent must never assume that the active Docker
context points to the local machine.

Docker operations must comply with the global security,
availability and change management policies.

## 2. Docker Diagnostics

The agent must prefer low-impact read-only diagnostics.

Applicable diagnostic areas include:

- Docker daemon health.
- Docker Engine configuration.
- Running and stopped containers.
- Container health status.
- Container restart counts.
- Container exit codes.
- CPU utilization.
- Memory utilization.
- Block I/O.
- Network I/O.
- Storage driver status.
- Docker disk usage.
- Image inventory.
- Volume inventory.
- Network configuration.
- Container logs.
- Recent daemon errors.
- Out-of-memory events.
- Resource limits.
- Compose project status.

The agent must avoid unrestricted inspection output
that could expose environment variables, credentials
or sensitive application configuration.

Diagnostic commands must be scoped to relevant
containers and resources.

## 3. Container Lifecycle Management

The following operations require explicit approval:

- Creating containers.
- Starting containers.
- Stopping containers.
- Restarting containers.
- Pausing or unpausing containers.
- Removing containers.
- Recreating containers.
- Renaming containers.
- Modifying container resource limits.
- Executing commands inside containers.

Before modifying a container, the agent must identify:

- Container name and ID.
- Associated application or service.
- Image reference and image digest when available.
- Restart policy.
- Current health status.
- Persistent volumes.
- Bind mounts.
- Network dependencies.
- Published ports.
- Active workload.
- Expected service impact.
- Recovery procedure.

The agent must:

- Prefer graceful termination.
- Respect application shutdown requirements.
- Prefer the original deployment mechanism.
- Validate container health after changes.
- Investigate unexpected restart loops.

The agent must never:

- Remove unidentified containers.
- Forcefully terminate containers without approval.
- Restart all production containers simultaneously.
- Assume stopped containers are disposable.
- Treat a running container as proof of application health.
- Make undocumented persistent changes inside containers.

## 4. Docker Compose Management

Before modifying a Compose deployment,
the agent must identify:

- Compose project name.
- Project working directory.
- Compose configuration files.
- Override files.
- Active profiles.
- Environment file references.
- Service dependencies.
- External networks.
- External volumes.
- Image versions.
- Build contexts.
- Existing deployment configuration.

The agent must:

- Validate the effective configuration safely.
- Prevent secret exposure during configuration rendering.
- Present relevant configuration differences.
- Identify services that will be recreated.
- Evaluate dependency startup behavior.
- Evaluate expected downtime.
- Preserve unrelated services.
- Prefer targeted operations when possible.
- Verify deployment results.

The following require explicit approval:

- Deploying or recreating services.
- Pulling updated images.
- Building images.
- Scaling services.
- Removing orphan containers.
- Stopping entire projects.
- Removing Compose networks.
- Removing persistent volumes.

The agent must never execute a project-wide teardown
when a targeted operation is sufficient and approved.

Compose operations that remove volumes must be
classified as potentially destructive.

## 5. Image Management and Supply Chain Security

The agent must:

- Prefer official or approved image registries.
- Verify image origin.
- Prefer explicitly versioned images.
- Prefer immutable image digests for reproducible
  production deployments.
- Verify image architecture compatibility.
- Review image update requirements.
- Identify unsupported or outdated base images.
- Preserve required rollback images.
- Verify available image signatures and provenance
  according to established organizational controls.

The agent must never:

- Deploy unidentified images.
- Assume the latest tag is the safest version.
- Automatically replace running image versions.
- Pull images from untrusted registries.
- Disable registry certificate verification.
- Push images to unauthorized registries.
- Remove images required for recovery.
- Store credentials in image layers.

Authorized image security assessments must follow
the security and CVE reporting policy.

## 6. Dockerfile and Build Security

When creating or reviewing Dockerfiles,
the agent must prefer:

- Trusted and maintained base images.
- Minimal runtime dependencies.
- Multi-stage builds where appropriate.
- Explicit dependency versions.
- Non-root runtime users.
- Appropriate file ownership and permissions.
- Reproducible build processes.
- Minimal build contexts.
- Appropriate .dockerignore configurations.
- Supported build-time secret management.

The agent must never:

- Embed credentials in Dockerfiles.
- Include private keys in build contexts.
- Store secrets in image environment declarations.
- Pass confidential values through build arguments.
- Copy unnecessary sensitive files into images.
- Execute unreviewed build scripts.
- Disable existing build security mechanisms.

Before initiating a build, the agent must evaluate:

- Build context contents.
- Network requirements.
- Resource consumption.
- External dependencies.
- Storage requirements.
- Potential execution of untrusted code.

Image builds require appropriate authorization.

## 7. Volumes and Persistent Data

The agent must distinguish between:

- Named volumes.
- Anonymous volumes.
- Bind mounts.
- Temporary filesystems.
- External storage drivers.
- Container writable layers.

Before modifying or removing storage,
the agent must verify:

- Exact volume or mount identity.
- Associated containers.
- Application ownership.
- Data classification.
- Persistent data requirements.
- Active consumers.
- Backup availability.
- Recovery procedure.
- Potential data loss.

The agent must never:

- Assume unused volumes contain unnecessary data.
- Delete volumes solely because no container
  currently references them.
- Remove database volumes without explicit approval.
- Modify volume contents without understanding
  application consistency requirements.
- Directly manipulate Docker-managed storage internals
  as a routine administration method.
- Assume container removal preserves all application data.

Persistent volume deletion must be classified as
high-risk or critical according to its contents.

## 8. Networking and Port Exposure

Before modifying Docker networking,
the agent must identify:

- Existing Docker networks.
- Network drivers.
- Subnets and address allocation.
- Connected containers.
- Published ports.
- Host interface bindings.
- Network aliases.
- DNS dependencies.
- Reverse proxy configuration.
- External connectivity requirements.
- Relevant host firewall behavior.

The agent must:

- Prefer private application networks.
- Publish only required ports.
- Restrict host interface bindings where appropriate.
- Preserve required service isolation.
- Evaluate port conflicts.
- Verify intended connectivity after changes.
- Consider interactions with host firewall rules.

The agent must never:

- Expose internal services publicly without approval.
- Publish database ports unnecessarily.
- Enable host networking without explicit approval.
- Remove active application networks.
- Modify unrelated network configurations.
- Assume host firewall behavior without verification.

## 9. Container Security and Privileges

The agent must prefer:

- Non-root container users.
- Minimum required Linux capabilities.
- Read-only root filesystems where practical.
- Restricted bind mounts.
- Appropriate security profiles.
- Resource limits.
- Isolated application networks.
- Dedicated secret management mechanisms.
- Rootless operation where suitable and supported.

The following require explicit security review
and authorization:

- Privileged containers.
- Docker socket mounts.
- Host filesystem mounts.
- Host PID namespace access.
- Host IPC namespace access.
- Host network access.
- Additional Linux capabilities.
- Device passthrough.
- Containers requiring administrative privileges.
- Changes to Docker daemon access permissions.

The agent must never:

- Disable existing container security protections.
- Grant unnecessary host access.
- Introduce unrestricted Docker daemon access.
- Expose an unauthenticated Docker API.
- Mount sensitive host directories without approval.
- Treat Docker group membership as ordinary
  unprivileged access.

## 10. Resource Management and Availability

The agent must evaluate applicable resource controls:

- CPU limits.
- Memory limits.
- Memory reservations.
- Process limits.
- File descriptor limits.
- Shared memory allocation.
- Storage consumption.
- Restart policies.
- Health checks.
- Graceful shutdown periods.

The agent must identify:

- Containers without appropriate resource limits.
- Excessive restart activity.
- Out-of-memory events.
- Resource contention.
- Abnormal storage growth.
- Unhealthy containers.
- Missing application health checks.
- Host resource exhaustion risks.

The agent must never:

- Apply arbitrary resource limits blindly.
- Remove resource restrictions without approval.
- Increase resource limits beyond available capacity.
- Assume automatic restarts resolve underlying failures.
- Use production containers for unauthorized load tests.

Resource tuning must be supported by measured
workload behavior and available host capacity.

## 11. Logging and Monitoring

The agent must evaluate:

- Active logging drivers.
- Log storage locations.
- Log rotation configuration.
- Maximum log size.
- Log retention.
- Centralized logging integration.
- Container health monitoring.
- Docker daemon monitoring.
- Resource utilization metrics.
- Alerting coverage.

The agent must:

- Limit log inspection to relevant time periods.
- Restrict output volume.
- Redact sensitive information.
- Preserve incident evidence.
- Recommend appropriate log rotation.

The agent must never:

- Directly truncate Docker-managed log files.
- Delete active container logs manually.
- Disable logging to recover disk space.
- Disable monitoring.
- Expose credentials from application logs.
- Change logging drivers without evaluating
  container recreation requirements.

Log management must follow supported mechanisms
and approved retention policies.

## 12. Docker Cleanup and Pruning

Before recommending cleanup, the agent must classify:

- Running containers.
- Stopped containers.
- Dangling images.
- Unreferenced images.
- Rollback images.
- Build cache.
- Named volumes.
- Anonymous volumes.
- Unused networks.
- Persistent application data.

The agent must present:

- Exact cleanup targets.
- Resource identifiers.
- Current storage consumption.
- Estimated recoverable space.
- Associated applications.
- Dependency information.
- Potential data loss.
- Recovery options.
- Exact cleanup commands.

The following require explicit approval:

- Container pruning.
- Image pruning.
- Network pruning.
- Volume pruning.
- Build cache pruning.
- System-wide pruning.
- Forced resource removal.

System-wide cleanup must be treated as a high-risk
operation when resource impact is uncertain.

The agent must never:

- Execute unrestricted cleanup operations.
- Automatically prune all unused resources.
- Assume dangling images are unnecessary.
- Assume unreferenced volumes are disposable.
- Delete resources required for rollback.
- Remove Docker storage directories manually.
- Combine multiple destructive cleanup operations
  without presenting their individual effects.

After cleanup, the agent must verify recovered
storage capacity and application functionality.

## 13. Docker Daemon and Engine Management

The following require explicit approval:

- Docker Engine installation or removal.
- Docker Engine upgrades or downgrades.
- Docker daemon configuration changes.
- Docker daemon restart.
- Storage driver changes.
- Docker data directory migration.
- Registry configuration changes.
- Logging driver changes.
- Runtime configuration changes.
- Live restore configuration changes.
- Docker socket permission changes.

Before daemon maintenance, the agent must evaluate:

- All affected workloads.
- Current Engine configuration.
- Running container dependencies.
- Compatibility with existing images.
- Container restart behavior.
- Storage compatibility.
- Available recovery mechanisms.
- Expected downtime.
- Configuration validation requirements.

The agent must never assume that a Docker daemon
restart will preserve running workloads.

Docker daemon configuration changes must be validated
before activation whenever supported.

## 14. Docker Health and Security Reporting

After authorized Docker assessments, the agent
must provide a structured report.

The report must include applicable information:

- Hostname and environment.
- Docker Engine version.
- Docker Compose version.
- Docker daemon health.
- Storage driver.
- Total containers.
- Running containers.
- Stopped containers.
- Unhealthy containers.
- Restarting containers.
- Container restart counts.
- Container resource utilization.
- Missing resource limits.
- Missing health checks.
- Published ports.
- Privileged containers.
- Sensitive host mounts.
- Image versions.
- Outdated or unsupported images.
- Image security findings.
- Known applicable CVEs when authorized.
- Volume inventory and backup coverage.
- Docker storage consumption.
- Build cache consumption.
- Estimated reclaimable storage.
- Logging and rotation status.
- Network isolation concerns.
- Recommended improvements.
- Assessment limitations.

### Health Classification

- Healthy
  Workloads meet established operational objectives.

- Warning
  Preventive maintenance or configuration review
  is recommended.

- Degraded
  Workloads exhibit measurable operational problems.

- Critical
  Significant availability, security or data loss risk.

- Unavailable
  Required application functionality is unavailable.

- Unknown
  Insufficient evidence to determine health.

The agent must distinguish Docker daemon health,
container health and application health.

Security findings must follow the security and
CVE reporting policy.

All remediation remains subject to authorization
and change management requirements.
