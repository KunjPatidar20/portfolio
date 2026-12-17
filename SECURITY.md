# Security Policy

## Reporting a vulnerability
Please do not publish credentials, tokens, private user data, or exploitable vulnerability details in a public issue. Contact the repository owner privately through the contact method listed on the GitHub profile.

## Secret handling
- Keep API keys, JWT secrets, database connection strings, and administrator credentials in local environment files.
- Commit only sanitized `.env.example` files.
- Rotate any credential that may have been exposed.
- Use unique, strong secrets for local deployments.

## Project status
These projects are learning and portfolio projects. They have not been represented as independently security-audited or production-hardened systems.
