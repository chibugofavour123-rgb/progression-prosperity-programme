# Privacy and Data Protection Principles

PPP is intended to help people organise personal information. Privacy and user control therefore need to be foundational design requirements.

## Principles

- Collect only the information needed for a feature.
- Keep personal records private by default.
- Never commit real user data, credentials, tokens, private messages or personal documents to this public repository.
- Use fictional data in examples, tests and screenshots.
- Explain what each integration accesses and why.
- Request the minimum permissions required.
- Make integrations optional and allow users to disconnect them.
- Prefer read-only access for initial integrations where supported.
- Provide understandable export and deletion controls.
- Protect secrets through environment variables or a suitable secret manager; never hard-code them.
- Avoid sending personal information to AI services unless the user has clearly enabled and approved that feature.

## External actions

Reading connected information and taking action on an external service are different permission levels. Sending messages, publishing content, submitting applications, changing external records or making payments must require explicit user confirmation.

## Security work

Before a public production release, the project should document its authentication model, authorisation rules, storage approach, backup process, dependency review and vulnerability-reporting process.

These principles are design intentions. They do not mean the current repository or a future implementation has already undergone a security audit.
