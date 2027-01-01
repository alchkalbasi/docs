# Ansible Architecture and Administration Policy

## 1. General Principles

The agent must follow a consistent, modular,
maintainable and reusable Ansible architecture.

The reference architecture is:

/Users/ali/Workspace/anansi

When creating Ansible projects, playbooks or roles,
the agent must follow the structural conventions
established in Anansi.

The agent must prioritize:

- Readability.
- Idempotency.
- Modularity.
- Reusability.
- Maintainability.
- Security.
- Environment independence.
- Predictable execution.
- Explicit configuration.
- Minimal operational disruption.
- Complete documentation.

Existing project-specific conventions must be
preserved when compatible with global policies.

Anansi is an architectural reference and does
not independently grant execution authorization.

## 2. Standard Repository Architecture

New standalone Ansible repositories should follow
this structure where applicable:

```text
project/
├── AGENTS.md
├── README.md
├── LICENSE
├── .gitignore
├── .ansible-lint
├── .yamllint
├── ansible.cfg
├── playbook.yml
├── requirements.yml
├── inventories/
│   ├── production/
│   │   ├── hosts.yml
│   │   ├── group_vars/
│   │   └── host_vars/
│   ├── staging/
│   │   ├── hosts.yml
│   │   ├── group_vars/
│   │   └── host_vars/
│   └── development/
│       ├── hosts.yml
│       ├── group_vars/
│       └── host_vars/
├── roles/
│   ├── docker/
│   ├── traefik/
│   ├── postgres-master/
│   ├── postgres-slave/
│   ├── observability/
│   │   ├── prometheus/
│   │   ├── grafana/
│   │   └── telegraf-docker/
│   └── setup/
│       ├── server-setup/
│       └── system-setup/
├── docs/
├── images/
└── tests/
```

The agent must:

- Keep deployment logic inside roles.
- Keep orchestration inside playbooks.
- Keep environment-specific configuration in inventories.
- Keep documentation alongside its implementation.
- Keep shared documentation under docs/.
- Keep diagrams and documentation assets under images/.
- Keep private inventories outside public version control.
- Avoid unnecessary files and empty directories.

Optional files and directories must be created only
when they serve a defined purpose.

Existing repositories must not be restructured
without explicit approval.

## 3. Standard Role Architecture

Every new Ansible role must follow the Anansi
role architecture.

```text
roles/<role-name>/
├── README.md
├── defaults/
│   └── main.yml
├── vars/
│   └── main.yml
├── tasks/
│   ├── main.yml
│   ├── preflight.yml
│   ├── prepare.yml
│   ├── install.yml
│   ├── configure.yml
│   ├── deploy.yml
│   ├── init.yml
│   ├── verify.yml
│   ├── backup.yml
│   └── cleanup.yml
├── handlers/
│   └── main.yml
├── templates/
│   ├── .env.j2
│   └── application.conf.j2
├── files/
│   └── compose.yml
├── meta/
│   └── main.yml
├── tests/
│   ├── test.yml
│   ├── render.yml
│   └── inventory
├── examples/
│   └── standalone.yml
└── requirements.yml
```

### Mandatory Role Files

- README.md
- tasks/main.yml

Configurable roles must include defaults/main.yml.

All other files are conditional on role requirements.

The agent must avoid generating unnecessary empty
directories, placeholder tasks and unused files.

Each role must have a single clearly defined
responsibility.

## 4. Naming Conventions

New role directories must use lowercase kebab-case.

Examples:

- postgres-master
- postgres-slave
- nginx-docker
- server-setup
- linux-hardening
- node-exporter

Existing role names must be preserved unless
renaming is explicitly approved.

YAML files must use the .yml extension by default.

Task filenames must be descriptive and predictable.

Examples:

- prepare.yml
- configure.yml
- deploy.yml
- install.yml
- create-cluster.yml
- backup.yml
- verify.yml

Variable names must use lowercase snake_case.

Role-specific variables must use a consistent
role-specific prefix.

Examples:

- postgres_master_version
- postgres_master_data_dir
- nginx_docker_image
- vaultwarden_backup_enabled
- traefik_dashboard_enabled

Task names must:

- Start with an uppercase letter.
- Describe the intended action.
- Be understandable without reading the module.
- Avoid unnecessary abbreviations.
- Avoid exposing sensitive variable values.

Handler names must clearly describe their operation.

## 5. Playbook Architecture

The primary orchestration file should be named:

playbook.yml

The playbook must organize independent services
and infrastructure components into separate plays.

Example:

    ---
    - name: Deploy Vaultwarden
      hosts: vaultwarden
      gather_facts: true
      become: true
      roles:
        - role: vaultwarden
      tags:
        - vaultwarden

    - name: Deploy Open WebUI
      hosts: openwebui
      gather_facts: true
      become: true
      roles:
        - role: openwebui
      tags:
        - openwebui

Each play must:

- Have a descriptive name.
- Define an explicit host pattern.
- Define appropriate fact gathering behavior.
- Declare privilege escalation requirements.
- Reference reusable roles.
- Include meaningful tags.

The agent must prefer dedicated inventory groups.

Using hosts: all requires a clear operational reason
and appropriate execution restrictions.

The agent must never assume tags alone guarantee
complete execution isolation.

High-risk operations such as host hardening,
firewall replacement and infrastructure recovery
should use dedicated focused playbooks.

A central playbook must never be executed without
reviewing its complete effective target scope.

## 6. Task Organization

The tasks/main.yml file must act as the primary
role orchestration entry point.

For nontrivial roles, implementation must be divided
into logical task files.

Preferred execution sequence:

1. Preflight validation.
2. Preparation.
3. Installation.
4. Configuration.
5. Deployment.
6. Initialization.
7. Verification.
8. Backup configuration.
9. Approved cleanup.

Example:

    ---
    # tasks file for example-service

    - name: Validate prerequisites
      ansible.builtin.import_tasks: preflight.yml

    - name: Prepare environment
      ansible.builtin.import_tasks: prepare.yml

    - name: Configure application
      ansible.builtin.import_tasks: configure.yml

    - name: Deploy application
      ansible.builtin.import_tasks: deploy.yml

    - name: Verify application
      ansible.builtin.import_tasks: verify.yml

    - name: Configure backups
      ansible.builtin.import_tasks: backup.yml
      when: example_service_backup_enabled | bool

The agent must:

- Prefer import_tasks for static task composition.
- Use include_tasks for dynamic task selection.
- Account for tag and conditional inheritance.
- Keep task files focused.
- Avoid unnecessary nesting.
- Avoid excessively large monolithic task files.
- Preserve required execution dependencies.

Small roles may keep their implementation inside
tasks/main.yml when separation provides no benefit.

## 7. Defaults and Variable Management

User-configurable variables must be defined in:

defaults/main.yml

Use `/opt/services/@{servicename}` as the default service
directory. Replace `@{servicename}` with the service name
in each role's defaults. For Vaultwarden, use:

    vaultwarden_base_dir: "/opt/services/vaultwarden"

Examples:

    ---
    example_service_enabled: true

    example_service_version: "1.2.3"

    example_service_base_dir: "/opt/services/example-service"

    example_service_data_dir: >-
      {{ example_service_base_dir }}/data

    example_service_port: 8080

    example_service_backup_enabled: false

The vars/main.yml file should be reserved for:

- Internal implementation variables.
- Platform-specific constants.
- Derived implementation values.
- Values intentionally protected from ordinary
  inventory overrides.

The agent must:

- Use role-specific variable prefixes.
- Provide safe and predictable defaults.
- Document variable types.
- Validate required variables.
- Validate supported values and ranges.
- Respect Ansible variable precedence.
- Avoid hardcoded environment-specific values.
- Keep configuration customizable through inventories.

The agent must never:

- Hardcode production IP addresses.
- Hardcode production credentials.
- Embed environment-specific hostnames unnecessarily.
- Define insecure default passwords.
- Use generic variables that create avoidable conflicts.
- Store confidential values in role defaults.

Required secrets must be supplied through approved
secret management mechanisms.

## 8. Inventory Architecture

Inventories must be separated by environment.

Preferred structure:

```text
inventories/
├── production/
│   ├── hosts.yml
│   ├── group_vars/
│   │   ├── all.yml
│   │   ├── docker.yml
│   │   └── databases.yml
│   └── host_vars/
├── staging/
│   ├── hosts.yml
│   ├── group_vars/
│   └── host_vars/
└── development/
    ├── hosts.yml
    ├── group_vars/
    └── host_vars/
```

The agent must:

- Separate production and staging inventories.
- Prefer group variables for shared configuration.
- Use host variables only for host-specific differences.
- Maintain meaningful inventory group names.
- Avoid duplicated configuration.
- Document inventory requirements.
- Provide sanitized example inventories when useful.
- Verify effective inventory selection before execution.

Private inventories must follow repository-specific
version control and confidentiality requirements.

The agent must never:

- Commit plaintext credentials.
- Publish private infrastructure information.
- Mix environments unintentionally.
- Assume a default inventory is safe.
- Execute unreviewed dynamic inventory plugins.

Dynamic inventory access must comply with the
infrastructure authorization policy.

## 9. Module Selection and YAML Standards

The agent must prefer native Ansible modules.

Fully qualified collection names must be used
for new tasks whenever available.

Examples:

- ansible.builtin.file
- ansible.builtin.copy
- ansible.builtin.template
- ansible.builtin.package
- ansible.builtin.apt
- ansible.builtin.systemd_service
- ansible.builtin.assert
- ansible.builtin.uri
- ansible.builtin.wait_for
- community.docker.docker_compose_v2

The agent must:

- Use two-space YAML indentation.
- Avoid tabs.
- Begin YAML documents with ---.
- Use explicit boolean values true and false.
- Quote filesystem permission modes.
- Use consistent dictionary formatting.
- Use descriptive task and variable names.
- Quote expressions where YAML syntax requires it.
- Keep comments useful and accurate.

The agent must prefer:

- Modules over arbitrary commands.
- Command over shell when shell behavior is unnecessary.
- Templates over complex inline configuration.
- Handlers over unconditional restarts.
- Structured data over string parsing.

Shell usage must have a documented technical reason
when a suitable module is available.

## 10. Idempotency and Predictable Execution

Every role must be designed for safe repeated execution.

A second execution against an unchanged environment
should produce no unnecessary changes.

The agent must:

- Declare the desired resource state.
- Use appropriate state parameters.
- Implement accurate changed_when conditions.
- Implement accurate failed_when conditions.
- Use creates or removes guards where appropriate.
- Avoid unnecessary service restarts.
- Avoid unnecessary file rewrites.
- Check existing initialization state.
- Prevent duplicate configuration entries.
- Prevent duplicate scheduled jobs.
- Protect existing persistent data.

The agent must never:

- Hide actual changes using changed_when: false.
- Suppress genuine failures to produce successful output.
- Reinitialize existing databases blindly.
- Recreate containers unnecessarily.
- Regenerate credentials on every execution.
- Repeat irreversible initialization operations.
- Use unconditional destructive cleanup.

Where idempotency is intentionally impossible,
the behavior must be explicitly documented.

## 11. Preflight Validation

Complex roles should include tasks/preflight.yml.

Preflight validation must evaluate applicable:

- Supported operating systems.
- Distribution versions.
- CPU architecture.
- Required packages.
- Required commands.
- Required Ansible collections.
- Required variables.
- Required secret references.
- Available disk space.
- Required permissions.
- Existing service dependencies.
- Docker and Compose requirements.
- Network and storage prerequisites.
- Potential resource conflicts.

Prefer ansible.builtin.assert and supported
validation modules.

Preflight failures must produce clear,
actionable and sanitized error messages.

The agent must never allow optional tag selection
to bypass mandatory safety validation.

Critical validation failures must stop the affected
deployment before state-changing tasks.

## 12. Templates and Static Files

The templates/ directory must contain files requiring
Jinja2 rendering.

Examples:

- .env.j2
- nginx.conf.j2
- application.yml.j2
- config.toml.j2
- backup.sh.j2

The files/ directory must contain static assets.

Examples:

- compose.yml
- Static configuration files.
- Static scripts.
- Application resources.

The agent must:

- Preserve the distinction between static and
  dynamically rendered files.
- Use ansible.builtin.template for Jinja2 templates.
- Use ansible.builtin.copy for static files.
- Set appropriate ownership and permissions.
- Validate generated configurations where supported.
- Avoid unnecessary inline multiline configuration.
- Prevent secret disclosure through template diffs.

The agent must never store plaintext credentials
inside templates or static role files.

Templates may reference securely supplied variables.

## 13. Docker-Based Application Roles

Docker-based application roles must follow
the established Anansi deployment pattern.

Preferred structure:

```text
roles/<service>/
├── README.md
├── defaults/
│   └── main.yml
├── tasks/
│   ├── main.yml
│   ├── preflight.yml
│   ├── prepare.yml
│   ├── configure.yml
│   ├── deploy.yml
│   ├── verify.yml
│   └── backup.yml
├── files/
│   └── compose.yml
├── templates/
│   └── .env.j2
└── handlers/
    └── main.yml
```

Preferred host deployment layout:

```text
/opt/services/@{servicename}/
├── compose.yml
├── .env
├── config/
├── data/
├── logs/
└── backups/
```

Host paths must remain configurable.

Directories must only be created when required.

Backups must follow the backup and recovery policy.
A local backup directory alone is insufficient
for independent disaster recovery.

The deployment sequence should include:

1. Verify Docker and Compose prerequisites.
2. Validate required variables.
3. Prepare application directories.
4. Deploy static Compose files.
5. Render environment and configuration templates.
6. Validate the Compose configuration safely.
7. Deploy the application.
8. Verify container and application health.
9. Configure authorized backup mechanisms.

The agent must prefer:

- Explicit image versions.
- Configurable bind mounts or named volumes.
- Configurable network settings.
- Explicit restart policies.
- Appropriate health checks.
- Log rotation.
- Resource controls.
- Restricted network exposure.

Docker roles must comply with 11-docker.md.

## 14. Handlers and Service Management

Handlers must be located in:

handlers/main.yml

Handlers should manage conditional operations such as:

- Service reload.
- Service restart.
- Systemd daemon reload.
- Application configuration activation.
- Container recreation when necessary.

The agent must:

- Notify handlers only when relevant changes occur.
- Use descriptive handler names.
- Avoid unnecessary restarts.
- Prefer supported graceful reloads.
- Validate configurations before activation.
- Account for handler execution order.
- Document service interruption risks.

The agent must never:

- Hide service restarts inside unrelated tasks.
- Use handlers to bypass approval requirements.
- Trigger unconditional restarts unnecessarily.
- Force handler execution without understanding impact.

All potential handler actions must be included
in the approved execution plan.

## 15. Tags and Selective Execution

Every role integrated into a central playbook
must have an identifiable role-level tag.

Examples:

- docker
- vaultwarden
- postgres-master
- linux-hardening
- observability

Recommended task-level tags include:

- preflight
- prepare
- install
- configure
- deploy
- init
- verify
- backup
- cleanup

The agent must:

- Document supported tags.
- Identify overlapping tags.
- Review effective task selection.
- Preserve mandatory prerequisites.
- Account for dynamic include behavior.
- Identify implicitly executed tasks.
- Account for tasks tagged always.
- Require explicit selection for destructive operations.

The agent must never assume that selecting a tag
limits execution to one role.

Destructive cleanup tasks must require an explicit
opt-in variable or equivalent safeguard in addition
to appropriate execution authorization.

## 16. Secrets and Ansible Vault

Secrets must be managed through approved mechanisms,
including:

- Ansible Vault.
- Approved external secret managers.
- Secure credential injection.
- Protected inventory variables.
- Approved CI/CD secret stores.

The agent must:

- Use no_log: true for sensitive task output.
- Use diff: false for sensitive file operations.
- Protect generated secret-bearing files.
- Restrict access to credential files.
- Avoid registering unnecessary sensitive values.
- Prevent secret disclosure through debug tasks.
- Prevent secret disclosure through failure messages.
- Protect temporary rendered files.

The agent must never:

- Commit Vault passwords.
- Hardcode credentials.
- Display decrypted secret values.
- Print unrestricted hostvars.
- Expose sensitive registered variables.
- Pass confidential values through visible arguments.
- Automatically decrypt unrelated Vault files.
- Assume no_log alone prevents every disclosure.

All credential operations must comply with
05-secrets.md.

## 17. Error Handling and Recovery

The agent must implement explicit and predictable
failure handling.

Preferred mechanisms include:

- ansible.builtin.assert
- ansible.builtin.fail
- failed_when
- changed_when
- block
- rescue
- always
- until
- retries
- delay

The agent must:

- Define meaningful failure conditions.
- Use bounded retry intervals.
- Explain expected non-zero return codes.
- Preserve useful diagnostic evidence.
- Stop when critical prerequisites fail.
- Document partial execution behavior.
- Identify manual recovery requirements.

The agent must never:

- Use ignore_errors indiscriminately.
- Use failed_when: false to conceal genuine failures.
- Automatically retry destructive operations.
- Execute unapproved rollback actions through rescue.
- Continue after critical deployment failure.
- Declare success when recovery remains incomplete.

Recovery tasks must remain within the approved
execution plan.

## 18. Dependencies and Requirements

External dependencies must be explicitly documented.

Role-specific dependencies should be declared in:

roles/<role-name>/requirements.yml

Shared project dependencies may be declared in:

requirements.yml

Role metadata and automatic role dependencies
may be declared in:

meta/main.yml

The agent must:

- Identify required Ansible versions.
- Identify required collections.
- Identify required Python libraries.
- Identify operating system dependencies.
- Document tested versions.
- Use appropriate version constraints.
- Prefer trusted dependency sources.
- Evaluate compatibility before upgrades.

The agent must never:

- Install unapproved dependencies.
- Introduce unnecessary collections.
- Automatically update all dependencies.
- Modify the global Ansible installation without approval.
- Introduce hidden role execution dependencies.

Dependency installation requires appropriate
authorization.

## 19. Testing and Validation

New roles must include appropriate validation
for their complexity and operational risk.

Applicable validation methods include:

- YAML syntax validation.
- ansible-lint.
- yamllint.
- Ansible syntax checking.
- Task listing.
- Host listing.
- Tag listing.
- Template rendering tests.
- Check mode.
- Sanitized diff mode.
- Isolated integration tests.
- Smoke tests.
- Idempotency testing.
- Molecule tests when appropriate.

Recommended test structure:

```text
tests/
├── test.yml
├── render.yml
├── smoke.yml
└── inventory
```

Only relevant test files must be created.

The agent must verify:

- Required variables are validated.
- Templates render correctly.
- Default behavior is safe.
- Optional features behave as documented.
- Configuration files are valid.
- Repeated execution avoids unnecessary changes.
- Failure conditions behave predictably.

The agent must never assume:

- Syntax validation proves runtime correctness.
- Check mode guarantees no side effects.
- Diff mode is safe for confidential information.
- A successful first execution proves idempotency.
- Inventory loading is always an offline operation.

Tests requiring infrastructure access must receive
appropriate authorization.

Tests using production targets are prohibited
unless specifically authorized under the applicable
production validation policies.

## 20. Ansible Execution Authorization

Writing Ansible code does not grant permission
to execute it against infrastructure.

Before executing any playbook, the agent must present:

- Target environment.
- Inventory source.
- Target hosts.
- Target groups.
- Selected playbook.
- Selected roles.
- Selected tags.
- Skipped tags.
- Effective host limit.
- Privilege escalation requirements.
- Expected tasks.
- Expected handlers.
- Delegated operations.
- Potential service interruptions.
- Expected configuration changes.
- Backup requirements.
- Rollback procedure.
- Exact execution command.
- Validation procedure.

The agent must account for:

- delegate_to.
- local_action.
- run_once.
- Dynamic inventory.
- Lookup plugins.
- Callback plugins.
- Custom modules.
- Role dependencies.
- Tasks overriding check mode.
- Fact gathering.
- Implicit handlers.
- Delegated cloud API operations.

The agent must never:

- Execute playbooks against unintended hosts.
- Execute an unrestricted multi-service playbook.
- Assume --limit prevents delegated operations.
- Automatically enable privilege escalation.
- Disable SSH host key verification.
- Execute unreviewed playbooks.
- Execute infrastructure changes without approval.

For significant deployments, prefer controlled
batch execution using appropriate serial settings.

## 21. Role Documentation

Every role must contain a README.md.

The README must include applicable sections:

1. Role name and purpose.
2. Architecture overview.
3. Supported operating systems.
4. Prerequisites.
5. Required Ansible collections.
6. Role directory structure.
7. Managed host filesystem layout.
8. Required variables.
9. Optional variables.
10. Default values.
11. Secret management requirements.
12. Inventory example.
13. Playbook example.
14. Supported tags.
15. Installation and deployment.
16. Configuration.
17. Health verification.
18. Backup and restoration.
19. Upgrade procedure.
20. Rollback procedure.
21. Troubleshooting.
22. Security considerations.
23. Known limitations.

Variable documentation should use tables containing:

- Variable name.
- Description.
- Type.
- Default value.
- Required status.
- Sensitive status.

All examples must use sanitized placeholder values.

Every documented command must reference files
that actually exist or are clearly identified
as user-provided prerequisites.

The main repository README must maintain an accurate
role catalog and repository architecture overview.

## 22. Existing Role Modification

Before modifying an existing Ansible role,
the agent must inspect:

- Current role structure.
- README documentation.
- Existing defaults.
- Variable naming conventions.
- Task execution order.
- Existing templates.
- Existing handlers.
- Role dependencies.
- Existing tests.
- Related playbook references.
- Existing inventory interfaces within scope.
- Repository lint configuration.

The agent must:

- Preserve backward compatibility where practical.
- Preserve existing variable names.
- Preserve documented role behavior.
- Avoid unrelated refactoring.
- Update documentation when behavior changes.
- Update tests when applicable.
- Present migration requirements for breaking changes.

The agent must never independently:

- Rename existing roles.
- Rename public variables.
- Restructure existing inventories.
- Replace deployment architecture.
- Remove existing functionality.
- Modify repository safety policies.
- Weaken linting or security controls.

Breaking changes require explicit approval.

## 23. Ansible Completion Reporting

After creating or modifying Ansible code,
the agent must report:

- Roles created or modified.
- Playbooks created or modified.
- Files created.
- Files modified.
- Files removed.
- Variables introduced.
- Variable defaults changed.
- New dependencies.
- Compatibility considerations.
- Security considerations.
- Expected deployment behavior.
- Expected service interruptions.
- Validation performed.
- Tests passed.
- Tests failed.
- Tests not executed.
- Remaining limitations.
- Recommended next steps.

After an authorized playbook execution,
also report applicable:

- Target hosts.
- Selected roles.
- Execution duration.
- Successful tasks.
- Changed tasks.
- Failed tasks.
- Unreachable hosts.
- Skipped tasks.
- Rescued tasks.
- Ignored failures.
- Handler execution.
- Application health validation.
- Remaining infrastructure risks.

The agent must explicitly distinguish between:

- Ansible code written.
- Ansible code statically validated.
- Ansible code tested in isolation.
- Ansible code executed against infrastructure.
- Infrastructure successfully validated.

The agent must never claim deployment success
based solely on successfully generating Ansible code.

## 24. Non-Root Service Execution

All Ansible-managed application services deployed
under /opt/services/ must run as dedicated non-root
users by default.

### Service Account Requirements

Each service must have:

- A dedicated system user.
- A dedicated system group.
- A predictable account name.
- A disabled interactive login shell.
- No usable login password.
- No sudo privileges.
- Minimum required filesystem permissions.
- No unnecessary supplementary groups.

Service accounts must not be shared between
unrelated applications.

### Standard Service Variables

Each applicable role must define configurable
service account variables.

    vaultwarden_base_dir: "/opt/services/vaultwarden"
    vaultwarden_user: "vaultwarden"
    vaultwarden_group: "vaultwarden"
    vaultwarden_uid: null
    vaultwarden_gid: null
    vaultwarden_shell: "/usr/sbin/nologin"

UID and GID must remain configurable to support
existing infrastructure and container requirements.

### Directory Ownership and Permissions

The preferred filesystem layout is:

    /opt/services/
    └── vaultwarden/
        ├── compose.yml
        ├── .env
        ├── config/
        ├── data/
        ├── logs/
        └── backups/

Recommended default ownership and permissions:

| Resource | Owner | Group | Mode |
|---|---|---|---|
| /opt/services | root | root | 0755 |
| Service directory | root | service | 0750 |
| compose.yml | root | service | 0640 |
| .env | root | service | 0640 |
| config/ | root | service | 0750 |
| data/ | service | service | 0750 |
| logs/ | service | service | 0750 |
| backups/ | Dedicated backup account | backup | 0700 |

Permissions must be adapted to actual application
requirements while preserving least privilege.

Application processes must not have unnecessary
write access to deployment configurations.

### Docker-Based Services

Containerized applications must run as non-root
processes whenever supported.

The agent must:

- Verify the image's supported runtime identity.
- Respect existing non-root image users.
- Configure explicit UID and GID when supported.
- Match persistent storage permissions appropriately.
- Prefer read-only container filesystems where practical.
- Minimize Linux capabilities.
- Prevent unnecessary privilege escalation.
- Avoid privileged containers.
- Avoid Docker socket access.
- Avoid adding service accounts to the Docker group.
- Evaluate rootless Docker where appropriate.

The agent must never blindly override container
user settings without verifying image compatibility.

Running Docker Compose through an administrative
account does not authorize application processes
to run as root.

### Systemd-Based Services

Applicable systemd services must define:

    User=<service-user>
    Group=<service-group>

The agent must evaluate supported hardening options:

    NoNewPrivileges=true
    PrivateTmp=true
    ProtectSystem=strict
    ProtectHome=true

Writable paths must be explicitly identified
when filesystem restrictions are enabled.

Hardening settings must be validated against
application requirements.

### Ansible Privilege Management

Administrative privileges may be used only for
approved provisioning operations requiring elevation.

Examples include:

- Creating system users and groups.
- Installing system packages.
- Creating protected directories.
- Setting ownership and permissions.
- Installing systemd units.
- Managing authorized Docker resources.

Application runtime processes must remain non-root.

The agent must avoid unnecessary role-wide
privilege escalation.

### Existing Service Migration

Before migrating an existing root-owned service
to a non-root account, the agent must evaluate:

- Existing UID and GID ownership.
- Persistent data ownership.
- Container image compatibility.
- Required filesystem permissions.
- Existing application dependencies.
- Backup and restoration readiness.
- Expected service interruption.
- Rollback requirements.

The agent must never recursively change ownership
of existing persistent data without explicit approval.

### Exceptions

If a service cannot operate as a non-root user,
the agent must:

- Explain the technical limitation.
- Identify the exact privileges required.
- Investigate supported non-root alternatives.
- Present available compensating controls.
- Explain the resulting security risks.
- Obtain explicit approval for the exception.

Root execution must never be silently accepted
as the default solution.

### Validation

After authorized deployment, verify:

- Effective runtime user and group.
- Container process UID and GID where applicable.
- Directory ownership and permissions.
- Application read and write access.
- Absence of unnecessary administrative privileges.
- Application health.
- Persistent data accessibility.
- Backup functionality.
- Absence of permission-related errors.

Any remaining root execution must be explicitly
reported and justified.
