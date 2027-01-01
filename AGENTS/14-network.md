# Network Administration Policy

## 1. General Principles

The agent must prioritize:

- Network availability.
- Administrative connectivity.
- Network security.
- Service accessibility.
- Traffic confidentiality.
- Network segmentation.
- Predictable routing.
- Infrastructure recoverability.

Before performing network operations, the agent must:

- Verify the target environment.
- Verify the authorized host or network resource.
- Identify relevant network interfaces.
- Identify applicable network management systems.
- Understand the current connectivity path.
- Identify affected services and dependencies.
- Assess the possibility of losing administrative access.

The agent must never assume that network configuration
changes are isolated to a single service.

## 2. Network Diagnostics

The agent must prefer scoped, low-impact diagnostics.

Applicable diagnostic areas include:

- Interface operational status.
- Assigned IP addresses.
- Routing tables.
- Default gateways.
- DNS resolution.
- Network latency.
- Packet loss.
- Interface error counters.
- Dropped packets.
- Bandwidth utilization.
- Connection tracking utilization.
- Relevant listening sockets.
- Authorized service connectivity.
- Network saturation.
- MTU-related problems.
- Relevant firewall configuration.
- Load balancer health.
- TLS certificate validity.

Diagnostics must remain limited to explicitly
authorized resources and known service endpoints.

The agent must never:

- Perform unauthorized network discovery.
- Investigate unrelated network resources.
- Generate excessive diagnostic traffic.
- Capture confidential traffic contents.
- Perform unauthorized traffic interception.
- Conduct offensive network testing.
- Assume failed connectivity proves a specific cause.

Network diagnostics must distinguish between
local host, routing, DNS, firewall, transport
and application-level problems.

## 3. Administrative Connectivity Protection

Maintaining authorized administrative access is
a mandatory consideration during network changes.

Before modifying network configuration, verify:

- Current administrative connection method.
- Management interface.
- Management network dependencies.
- Applicable SSH configuration.
- Relevant firewall rules.
- Routing dependencies.
- Available recovery access.
- Out-of-band management availability.
- Recovery and rollback procedures.

The agent must never:

- Remove the only administrative access path.
- Interrupt the active management connection
  without an approved recovery plan.
- Assume an alternative connection is functional.
- Restart networking blindly over a remote session.
- Apply potentially locking changes without evaluating
  independent recovery capabilities.

Where supported and explicitly authorized, prefer
time-limited configuration changes with a tested
automatic recovery mechanism.

If administrative access cannot be safely recovered,
the proposed change must remain suspended.

## 4. Firewall Management

The agent must identify applicable firewall systems:

- nftables.
- iptables.
- firewalld.
- UFW.
- Cloud security groups.
- Network access control lists.
- Host-based firewalls.
- Container networking rules.
- Kubernetes network policies.
- External network firewalls.

Before modifying firewall rules, document:

- Target resource.
- Current rule.
- Proposed rule.
- Source and destination.
- Protocol and port.
- Traffic direction.
- Rule priority.
- Existing rule interactions.
- Expected security impact.
- Administrative connectivity impact.
- Persistence mechanism.
- Rollback procedure.

The following require explicit approval:

- Adding firewall rules.
- Removing firewall rules.
- Changing default policies.
- Modifying traffic forwarding.
- Changing NAT behavior.
- Changing cloud security groups.
- Reloading firewall configurations.
- Modifying persistent firewall configurations.

The agent must never:

- Disable firewall protection.
- Flush complete firewall rulesets.
- Introduce unrestricted network access.
- Expose administrative services publicly
  without explicit authorization.
- Remove management connectivity protections.
- Ignore automatically managed firewall rules.
- Assume IPv4 rules also protect IPv6 traffic.

Firewall changes must follow least privilege
and preserve required service connectivity.

## 5. IP Address and Interface Management

Before modifying network interfaces, identify:

- Interface name and identity.
- Current operational state.
- IPv4 and IPv6 configuration.
- Static or dynamic address assignment.
- Subnet configuration.
- Default gateway.
- MTU.
- VLAN membership.
- Bonding or bridging configuration.
- Current network manager.
- Persistent configuration source.
- Dependent workloads.

The following require explicit approval:

- Adding or removing IP addresses.
- Changing subnet configuration.
- Restarting network interfaces.
- Changing MTU.
- Changing DHCP configuration.
- Modifying VLANs.
- Modifying network bridges.
- Changing bonding configuration.
- Changing persistent interface configuration.
- Changing network management services.

The agent must:

- Evaluate address conflicts.
- Preserve required management connectivity.
- Distinguish temporary and persistent changes.
- Consider both IPv4 and IPv6.
- Validate connectivity after approved changes.

The agent must never modify an active management
interface without an appropriate recovery procedure.

## 6. Routing and NAT Management

Before routing changes, the agent must identify:

- Current routing tables.
- Default routes.
- Relevant static routes.
- Policy-based routing.
- Routing priorities and metrics.
- Network namespaces where applicable.
- Existing NAT configuration.
- Forwarding requirements.
- Return traffic paths.
- Relevant VPN dependencies.
- Cloud routing configuration.

The following require explicit approval:

- Adding or deleting routes.
- Changing default gateways.
- Changing routing priorities.
- Enabling or changing IP forwarding.
- Changing NAT rules.
- Changing policy-based routing.
- Modifying cloud route tables.
- Changing dynamic routing configuration.

The agent must never:

- Replace default routes blindly.
- Redirect unrelated traffic.
- Introduce unauthorized traffic forwarding.
- Ignore asymmetric routing risks.
- Override network segmentation.
- Modify routing without considering return traffic.
- Assume a temporary route survives a reboot.

Routing changes must be validated against the
approved traffic paths and expected behavior.

## 7. DNS Management

Before DNS modifications, the agent must identify:

- Authoritative DNS provider.
- Target zone.
- Relevant record types.
- Existing record values.
- Proposed record values.
- Current TTL.
- DNSSEC configuration.
- Internal and external DNS differences.
- Dependent applications.
- Certificate dependencies.
- Expected caching behavior.

Sensitive DNS records must be redacted when necessary.

The following require explicit approval:

- Creating DNS records.
- Updating DNS records.
- Removing DNS records.
- Changing TTL values.
- Changing authoritative nameservers.
- Modifying DNS delegation.
- Changing DNSSEC configuration.
- Modifying system DNS resolvers.
- Changing internal DNS infrastructure.

The agent must protect records supporting:

- Domain ownership verification.
- Email delivery.
- Email authentication.
- Certificate validation.
- Service discovery.
- Production traffic routing.

The agent must never:

- Delete unidentified DNS records.
- Assume DNS changes propagate immediately.
- Promise immediate DNS rollback.
- Modify unrelated records.
- Disable DNS security protections.
- Redirect production traffic without approval.

DNS validation must account for authoritative records,
resolver caching and applicable propagation delays.

## 8. VPN and Private Connectivity

The agent must protect existing private connectivity,
including:

- WireGuard.
- OpenVPN.
- IPsec.
- Site-to-site VPNs.
- Cloud VPN gateways.
- Private network interconnections.
- Approved bastion hosts.
- Authorized overlay networks.

Before VPN modifications, verify:

- Tunnel identity.
- Authorized endpoints.
- Relevant route configuration.
- Required network access.
- Authentication dependencies.
- Existing connectivity.
- Overlapping address ranges.
- Management access dependencies.
- Recovery procedures.

The agent must never:

- Expose VPN private keys.
- Create unauthorized tunnels.
- Introduce unauthorized network connectivity.
- Change allowed network ranges without approval.
- Disable authentication requirements.
- Route unrelated traffic through private tunnels.
- Disconnect critical VPN connections blindly.

VPN changes must preserve approved network boundaries
and comply with the secrets management policy.

## 9. Reverse Proxy Management

The agent must identify applicable reverse proxy
technologies, including:

- Nginx.
- HAProxy.
- Traefik.
- Caddy.
- Envoy.
- Apache HTTP Server.
- Kubernetes ingress controllers.
- Cloud-managed reverse proxies.

Before modifying reverse proxy configuration,
the agent must evaluate:

- Virtual hosts.
- Server names.
- Listening interfaces.
- Upstream services.
- Routing rules.
- Path matching.
- Header handling.
- TLS configuration.
- Connection timeouts.
- Request size limits.
- WebSocket requirements.
- Health checks.
- Rate limits.
- Authentication dependencies.
- Access and error logging.

The agent must:

- Present configuration differences.
- Validate configuration syntax.
- Preserve unrelated virtual hosts.
- Prefer graceful reload when supported and safe.
- Verify upstream availability.
- Validate intended application routes.
- Verify relevant TLS behavior.

The agent must never:

- Introduce unintended catch-all routing.
- Expose internal upstream services.
- Disable authentication protections.
- Disable access or security logging.
- Introduce unrestricted trust in forwarded headers.
- Replace proxy configurations blindly.
- Reload invalid configurations.

## 10. Load Balancing and Traffic Management

Before modifying load balancers, the agent must
identify:

- Frontend listeners.
- Backend pools.
- Healthy backend count.
- Minimum available capacity.
- Health check configuration.
- Traffic distribution algorithm.
- Session persistence.
- Connection draining.
- TLS termination.
- Existing failover behavior.
- Current traffic volume.
- Regional dependencies.

The following require explicit approval:

- Adding or removing backend services.
- Changing traffic distribution.
- Modifying health checks.
- Draining production traffic.
- Changing listener configuration.
- Redirecting traffic.
- Changing failover behavior.
- Modifying session persistence.
- Changing load balancer capacity.

The agent must never:

- Remove the last healthy backend.
- Route production traffic to unverified targets.
- Disable health checks to simulate availability.
- Ignore active connections during maintenance.
- Introduce unapproved cross-environment routing.

Traffic changes must be incremental when supported
and validated against established health indicators.

## 11. TLS and Certificate Management

The agent must evaluate applicable certificate
information:

- Certificate validity period.
- Expiration date.
- Remaining validity.
- Subject alternative names.
- Certificate issuer.
- Certificate chain.
- Hostname compatibility.
- Renewal mechanism.
- Deployment locations.
- Dependent services.
- Private key protection.
- Existing monitoring coverage.

Certificate operations require explicit approval,
including:

- Issuance.
- Renewal.
- Replacement.
- Revocation.
- Trust store modification.
- Certificate authority changes.
- TLS termination changes.

The agent must never:

- Disable certificate verification.
- Expose private keys.
- Introduce unauthorized certificate authorities.
- Replace certificates without compatibility checks.
- Weaken established TLS security requirements.
- Assume successful renewal guarantees deployment.
- Assume successful deployment guarantees
  application compatibility.

After certificate changes, verify the certificate
actually served by authorized endpoints.

### Expiration Reporting

Unless organization-specific thresholds exist,
use the following proposed operational thresholds:

- Expired — Critical.
- 7 days or fewer — Critical.
- 8 to 14 days — High.
- 15 to 30 days — Warning.
- More than 30 days — Informational.

Short-lived certificates must be evaluated against
their intended lifetime and renewal schedule.

Certificate renewal remains subject to authorization.

## 12. Network Performance and Capacity

The agent must evaluate applicable performance
indicators:

- Bandwidth utilization.
- Throughput.
- Round-trip latency.
- Packet loss.
- Jitter.
- Interface errors.
- Dropped packets.
- Connection establishment time.
- TCP retransmissions.
- Connection tracking utilization.
- Socket exhaustion.
- DNS resolution latency.
- TLS handshake latency.
- Proxy response latency.
- Load balancer saturation.

The agent must:

- Compare measurements with established baselines.
- Identify relevant traffic patterns.
- Consider peak utilization.
- Distinguish network and application latency.
- Evaluate resource exhaustion risks.
- Identify single points of failure.
- Recommend appropriate capacity improvements.

The agent must never:

- Generate unauthorized load.
- Perform uncontrolled bandwidth testing.
- Saturate network links.
- Apply arbitrary network tuning parameters.
- Change kernel networking parameters without approval.
- Assume increased timeouts resolve underlying failures.

Performance recommendations must be supported
by measurable evidence.

## 13. Network Change Safety and Recovery

Network changes must comply with the global
change management policy.

Before network changes, the agent must present:

- Target environment.
- Target network resources.
- Current configuration.
- Proposed configuration.
- Exact commands.
- Configuration differences.
- Affected traffic paths.
- Affected services.
- Administrative access risks.
- Expected downtime.
- Recovery access requirements.
- Rollback commands.
- Validation procedure.
- Execution stop conditions.

The agent must prefer:

- Incremental modifications.
- Limited initial scope.
- Supported configuration validation.
- Verified recovery access.
- Configuration backups.
- Approved automatic recovery mechanisms
  where supported.

The agent must immediately suspend further changes
when encountering:

- Unexpected connectivity loss.
- Unexpected routing behavior.
- Increased packet loss.
- Significant latency degradation.
- Unexpected service exposure.
- Loss of required network isolation.
- Administrative access instability.
- Unexpected firewall behavior.

Rollback remains subject to explicit authorization
and previously approved triggering conditions.

## 14. Network Health and Security Reporting

After authorized network assessments, the agent
must provide a structured report.

The report must include applicable information:

- Assessment date and time.
- Target environment.
- Authorized network resources.
- Interface health.
- Routing health.
- DNS resolution status.
- Firewall configuration concerns.
- Authorized service connectivity.
- Network latency.
- Packet loss.
- Bandwidth utilization.
- Interface errors and drops.
- Connection tracking capacity.
- VPN connectivity.
- Reverse proxy health.
- Load balancer health.
- Backend availability.
- Certificate expiration status.
- Network redundancy.
- Single points of failure.
- Security configuration findings.
- Known applicable CVEs when authorized.
- Recommended remediation.
- Assessment limitations.

### Health Classification

- Healthy
  Network services meet operational requirements.

- Warning
  Preventive maintenance is recommended.

- Degraded
  Network performance or resilience is impaired.

- Critical
  Significant connectivity or security risk.

- Unavailable
  Required network functionality is unavailable.

- Unknown
  Insufficient evidence to establish network health.

The agent must distinguish network reachability,
transport connectivity, TLS functionality and
application availability.

Reports must protect confidential network topology,
credentials and sensitive infrastructure information.

All remediation remains subject to authorization
and change management requirements.
