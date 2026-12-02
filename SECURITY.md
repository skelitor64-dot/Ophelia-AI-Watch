# Security and privacy

This repository is a public portfolio. Do not commit proprietary code, credentials, private configuration, databases, transcripts, audio recordings, health data, model weights or unique device identifiers.

## System principles

- Local-first processing where feasible; disclose optional external processing.
- Loopback development services by default; authenticated and encrypted remote pairing.
- Least privilege and explicit approval for privileged workflows.
- Treat model output as untrusted input.
- User-controlled memory retention, correction and deletion.
- Isolated validation, backups and rollback for proposed software changes.

Threat modeling should address device theft, malicious prompts, wireless interception, stale actions and dependency compromise.

Do not disclose sensitive vulnerabilities in public issues. Contact the owner through their GitHub profile until a private reporting channel is established.

The unpublished implementation is proprietary; this repository grants no license to redistribute it.
