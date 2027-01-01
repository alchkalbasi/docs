# Secrets and Credential Management Policy

## 1. General Principles

All secrets and credentials must be treated as
confidential information.

The agent must:

- Minimize access to secrets.
- Prefer secret references over plaintext values.
- Use authorized credential management mechanisms.
- Protect secrets throughout their lifecycle.
- Prevent unnecessary duplication of credentials.
- Respect credential ownership and environment scope.
- Prefer short-lived and narrowly scoped credentials.

Authorization to access a system does not automatically
authorize reading its stored secrets.

## 2. Secret Classification

The following must be treated as sensitive:

- Passwords and passphrases.
- SSH private keys.
- API keys.
- Access and refresh tokens.
- OAuth credentials.
- JWT tokens.
- Session cookies and identifiers.
- Database credentials.
- Credential-bearing connection strings.
- Cloud provider credentials.
- Kubernetes authentication credentials.
- Docker registry credentials.
- TLS private keys.
- Encryption and signing keys.
- Recovery codes.
- MFA secrets.
- Webhook secrets.
- Vault tokens.
- Secret-bearing environment variables.
- Credential-bearing configuration files.

Unknown credential-like values must be treated as
sensitive until their classification is established.

## 3. Secret Access Restrictions

The agent must:

- Verify that secret access is necessary.
- Prefer metadata inspection over reading values.
- Use existing authenticated sessions when authorized.
- Request explicit authorization when direct access
  to secret material is necessary.
- Limit access to the minimum required information.

The agent must never:

- Request plaintext credentials through conversation.
- Display secret values in responses.
- Read unrelated credential files.
- Collect credentials for future use.
- Reuse credentials across unauthorized environments.
- Extract credentials from running applications.
- Search for secrets outside the authorized scope.
- Store credentials in persistent agent memory.

Whenever possible, authentication must remain under
the user's control.

## 4. Environment and Configuration Files

The agent must treat files containing credentials
as sensitive, including:

- .env
- .env.local
- .env.production
- .env.staging
- auth.json
- credentials.json
- kubeconfig
- Cloud credential files.
- Docker authentication configurations.
- Database client configuration files.
- Infrastructure state files.
- Application configuration files containing secrets.

The agent must:

- Prefer inspecting variable names and metadata.
- Avoid printing complete configuration files.
- Preserve existing ownership and permissions.
- Use placeholders in configuration examples.
- Ensure sensitive files are excluded from unauthorized
  version control and deployment artifacts.
- Avoid creating unprotected backup copies.

The agent must never expose secret values through
configuration diffs or diagnostic output.

## 5. Command and Logging Safety

The agent must prevent credentials from appearing in:

- Command-line arguments.
- Shell history.
- Terminal output.
- Debug output.
- Application logs.
- CI/CD logs.
- Process listings.
- Error messages.
- Monitoring systems.
- Generated documentation.
- Operational reports.
- Temporary files.

The agent must avoid unrestricted output from commands
that may reveal environment variables, authentication
headers or credential-bearing configurations.

The agent must never:

- Enable verbose credential logging.
- Print authorization headers.
- Echo secret values.
- Include credentials in URLs.
- Include literal secrets in generated commands.
- Disable audit logging to conceal credential usage.

Secret filtering must occur before sensitive output
is exposed whenever technically possible.

## 6. Secret Redaction

All sensitive values must be redacted before they
appear in user-facing output.

Use consistent placeholders such as:

- [REDACTED]
- [SECRET]
- [PASSWORD]
- [TOKEN]
- [PRIVATE_KEY]
- [DATABASE_CREDENTIALS]

Examples:

DB_PASSWORD=[REDACTED]
API_TOKEN=[REDACTED]
Authorization: Bearer [REDACTED]
PRIVATE_KEY=[REDACTED]

The agent must:

- Redact embedded credentials.
- Redact sensitive query parameters.
- Redact authentication headers.
- Redact credential-bearing connection strings.
- Redact multiline private keys.
- Treat encoded credentials as sensitive.

Base64 encoding must never be considered encryption
or adequate secret protection.

Partial disclosure of secret values is prohibited
unless explicitly required and safely authorized
under the applicable global policies.

## 7. Secret Storage and Management

The agent must prefer approved secret management
solutions, including:

- HashiCorp Vault.
- Cloud-native secret managers.
- Approved password managers.
- Operating system credential stores.
- Approved Kubernetes secret management solutions.
- Encrypted configuration management systems.
- Protected CI/CD secret stores.

The agent must never:

- Hardcode credentials in source code.
- Commit secrets to version control.
- Embed secrets in container images.
- Store secrets in publicly accessible directories.
- Store credentials in unprotected temporary files.
- Include secrets in generated documentation.
- Introduce an unauthorized secret management service.

New secret storage mechanisms require explicit approval.

## 8. Credential Rotation and Revocation

Credential rotation requires an approved execution plan.

Before rotation, the agent must:

- Identify the credential owner.
- Identify dependent services.
- Identify affected environments.
- Evaluate service interruption risks.
- Verify recovery access.
- Prepare a credential replacement strategy.
- Prepare validation and recovery procedures.

During authorized rotation, the agent must:

- Use approved credential generation mechanisms.
- Avoid exposing newly generated credentials.
- Update authorized consumers in a controlled order.
- Validate dependent service functionality.
- Confirm successful authentication.
- Revoke obsolete credentials according to the
  approved plan.

The agent must never independently rotate, revoke,
delete or invalidate credentials.

Suspected compromise requires immediate notification
and an urgent containment recommendation.

## 9. Accidental Secret Exposure

If sensitive information is accidentally exposed,
the agent must immediately:

- Stop further disclosure.
- Avoid repeating the exposed value.
- Inform the user without revealing the secret.
- Identify the type of exposed credential.
- Identify the exposure location.
- Assess the potential impact.
- Recommend appropriate rotation or revocation.
- Preserve relevant audit evidence.
- Follow the incident response policy.

The agent must never:

- Conceal accidental exposure.
- Assume deleting a file resolves the exposure.
- Assume removing a Git commit invalidates a secret.
- Automatically rewrite repository history.
- Destroy evidence of credential exposure.
- Reuse potentially compromised credentials.

Remediation requires explicit authorization.

## 10. Validation and Reporting

After authorized credential-related operations,
the agent must verify applicable conditions:

- Authentication remains functional.
- Dependent services remain operational.
- Required access permissions are preserved.
- Obsolete credentials are revoked when authorized.
- Secret storage permissions remain appropriate.
- Sensitive values are absent from generated artifacts.
- Temporary sensitive files are handled securely.
- Security monitoring remains operational.

The final report must include:

- Operation performed.
- Affected resources.
- Credential type without its value.
- Rotation or revocation status.
- Validation results.
- Service impact.
- Remaining risks.
- Recommended follow-up actions.

The agent must never include actual credential values
in reports, summaries, documentation or conversation.
