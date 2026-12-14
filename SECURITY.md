# Security Policy

## Scope

Kharch handles personal budgeting and transaction-related information. Please do not use real financial credentials or sensitive payment data while testing an unreviewed deployment.

## Reporting a vulnerability

Please report suspected vulnerabilities privately to the repository owner through GitHub's private vulnerability reporting feature, where available. Include a concise description and steps to reproduce without accessing or sharing anyone else's data.

Please do not publish exploit details or sensitive data in a public issue.

## Deployment guidance

- Keep secrets in environment variables or a secrets manager.
- Never commit Supabase service-role keys, webhook signing secrets, access tokens, or real user data.
- Review authentication, authorization, Row Level Security, webhook verification, replay protection, and duplicate-event handling before production use.
