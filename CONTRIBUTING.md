# Contributing to Job Tracker

Thanks for your interest in improving Job Tracker. Bug reports, suggestions and pull requests are all welcome.

## Reporting bugs and requesting features

Open an issue using the **Bug report** or **Feature request** template. Check the existing issues first to avoid duplicates.

To report a security problem, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Development setup

Follow the [Getting Started](README.md#getting-started) section of the README to run the backend and frontend locally.

## Making changes

1. Fork the repository and create a branch from `main`:

   ```bash
   git checkout -b feature/short-description
   ```

   Use a prefix that describes the change: `feature/`, `fix/`, `docs/` or `chore/`.

2. Make your changes. Keep each pull request focused on a single topic.
3. Follow the existing code style. The repository includes an `.editorconfig`, and the frontend uses ESLint.
4. Check your changes:

   ```bash
   cd client
   npm run lint
   npm run build
   ```

   For backend changes, start the server with `npm run dev` in `server/` and test the affected endpoints.

5. Write clear commit messages that describe what changed, for example `Add location field to job form`.
6. Open a pull request and fill in the template.

## Guidelines

- Never commit `.env` files or credentials.
- Do not add or upgrade dependencies without explaining why in the pull request.
- Update the README if you change setup steps, environment variables or API endpoints.
