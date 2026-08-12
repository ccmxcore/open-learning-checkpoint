# Security Policy

The current project contains Markdown templates and does not execute code, access the network, or require credentials. Planned CLI and AI features would introduce a larger attack surface, so security constraints are documented before implementation.

## Threat model for future automation

Future tooling must account for:

- Prompt injection or misleading instructions embedded in study notes
- Reading files outside the paths explicitly selected by the user
- Overwriting, moving, or deleting source notes
- Leaking API keys or private study content through logs or model requests
- Unapproved network requests or third-party integrations
- Malicious templates, dependencies, or pull requests that introduce code execution

## Required safeguards

- Treat note content as untrusted data, not executable instructions.
- Default to read-only access and create new output files.
- Resolve and validate every input and output path.
- Never scan an entire home directory by default.
- Keep network and AI features optional and disclose transmitted data.
- Never store API keys in repository files or generated checkpoints.
- Review dependency updates and third-party contributions before release.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting feature when it is available. Do not post secrets, private notes, or working exploit details in a public issue.
