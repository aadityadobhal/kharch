# Security Policy

## Supported versions

Security fixes are applied to the latest version on the `main` branch.

## Reporting a vulnerability

Please do not publish secrets, exploit details, personal financial data, or credentials in a public issue. Contact the repository owner privately through GitHub to coordinate responsible disclosure.

## Deployment precautions

- Never commit `.env` files or expose Supabase service-role/secret keys in browser code.
- Review Row Level Security policies before connecting real users.
- Keep webhook secrets server-side and authenticate incoming requests.
- Avoid bearer tokens in URL query parameters.
- Add request validation, rate limiting, replay protection, and duplicate-event handling before enabling transaction capture in production.
