# Security Policy

## Supported versions

Job Tracker is a personal project. Only the latest code on the `main` branch, and the live deployment built from it, receive security fixes.

## Reporting a vulnerability

Please **do not** open a public issue for security vulnerabilities.

Report them privately through GitHub's private vulnerability reporting:

1. Go to the repository's **Security** tab.
2. Click **Report a vulnerability**.
3. Describe the issue, the steps to reproduce it, and its possible impact.

If private reporting is not available, contact the maintainer through their GitHub profile: [@muhamed-shahid](https://github.com/muhamed-shahid).

I will acknowledge valid reports as soon as I can and keep you updated while a fix is prepared.

## Good practices for contributors

- Never commit `.env` files, database connection strings, JWT secrets or other credentials. Use `server/.env.example` as the template.
- Do not log secrets, tokens or passwords.
- If you accidentally commit a secret, rotate it immediately. Removing it from the code does not remove it from Git history.
