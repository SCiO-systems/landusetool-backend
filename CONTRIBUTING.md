# Contributing to LUP4LDN (backend)

Thank you for your interest in improving LUP4LDN — the Land Use Planning for
Land Degradation Neutrality tool. This repository contains the backend API
(Laravel / PHP). The companion frontend lives at
[`SCiO-systems/landusetool-frontend`](https://github.com/SCiO-systems/landusetool-frontend).

## Before you start

- Check open [Issues](../../issues) to see if your bug or idea is already tracked.
- For anything non-trivial, please open an issue first to discuss the change
  before investing time in a pull request.
- LUP4LDN is licensed under the GNU General Public License v3.0 (see
  `LICENSE`). By contributing, you agree that your contribution will be
  distributed under the same license.

## Reporting a bug

Open a new [Issue](../../issues/new) and include:

1. What you expected to happen, and what happened instead.
2. Steps to reproduce (API request/response, environment).
3. PHP version, and whether you are running via Sail/Docker or bare-metal.
4. Relevant log output (`storage/logs/laravel.log`), with any secrets removed.

Please do **not** open a public issue for a security vulnerability — see
`SECURITY.md` instead.

## Proposing a change

1. Fork the repository and create a branch from `main`:
   `git checkout -b fix/short-description`
2. Set up your local environment by following the steps in `README.md`.
3. Make your change, keeping it focused — separate unrelated fixes into
   separate pull requests.
4. Follow the existing code style (PSR-12; the repository includes a
   `StyleCI` configuration — please run it, or `./vendor/bin/pint`, before
   committing).
5. Add or update tests under `tests/` for any behavioural change, and confirm
   the suite passes:
   `php artisan test`
6. Update documentation (README, inline docblocks) where relevant.
7. Commit with a clear message describing the *why*, not just the *what*.
8. Open a pull request against `main`, describing the change and linking any
   related issue.

## Review process

A maintainer will review your pull request, may request changes, and will
merge once it is ready. For larger changes, please allow time for discussion
— LUP4LDN is used in active deployments (Tunisia, Burkina Faso, Senegal), so
changes to shared endpoints and data formats are reviewed with that in mind.

## Getting help

For questions about contributing, email **lup4ldn@scio.systems**.
