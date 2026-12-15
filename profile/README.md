# Deplox

Open-source Laravel packages by [Jonathan Goldman](https://github.com/jonagoldman). They started as code I kept copying between projects, so I pulled them out into packages. All of them target PHP 8.4+ and Laravel 13, are MIT licensed and install with Composer.

## Packages

### [laravel-shield](https://github.com/deplox/laravel-shield)

Token-based authentication for Laravel. A `dynamic` guard tries the session first and falls back to a bearer token, so the same app can serve a SPA and an API client. Tokens are stored as SHA-256 hashes and can carry a prefix for secret scanning. It also covers expiration, per-user token limits, pruning of expired tokens, SPA cookie auth with CSRF, login and logout actions, password reset and email verification helpers, and an `ActingAsToken` helper for tests.

```bash
composer require deplox/laravel-shield
```

### [laravel-essentials](https://github.com/deplox/laravel-essentials)

Stricter defaults applied when the app boots: immutable dates, strict models, an enforced morph map, automatic eager loading and password rules. It adds middleware for request IDs, security headers, HTTPS redirects in production, Content Security Policy and structured request logging. Artisan commands include `health` (checks database, cache and queue), `db:wait` (useful when containers start in the wrong order), `db:make` and `db:drop`. Every setting can be turned off in `config/essentials.php`.

```bash
composer require deplox/laravel-essentials
```

### [laravel-support](https://github.com/deplox/laravel-support)

A set of pieces you can use one at a time. Eloquent traits for expiration, slugs, `?search=` and `?sort=` against allowlists, `?include=` and `?with_count=` relationship loading, single-table inheritance and in-memory models. Validation rules for Eloquent-aware exists and unique checks, strong passwords and ULIDs. It also has an immutable password broker, a `Throttler` wrapper around `RateLimiter`, and `route:show`, a version of `route:list` with filters and JSON output.

```bash
composer require deplox/laravel-support
```

### [laravel-overseer](https://github.com/deplox/laravel-overseer)

Runtime inspection of a Laravel app through a facade: service providers, container bindings, singleton instances, routes with their middleware, and PHP, Laravel, Composer and database versions. Handy for diagnostic endpoints, Pest architecture tests or plain debugging. You can add your own inspectors through the `Inspector` interface.

```bash
composer require deplox/laravel-overseer
```

### [miravia-sdk](https://github.com/deplox/miravia-sdk)

PHP SDK for the Miravia marketplace API, built on Saloon v4. It covers orders, seller profiles, finance, products (v1 and v2), returns, refunds and fulfillment. Every request is signed with HMAC-SHA256, and tokens are generated and refreshed automatically. Responses come back as typed DTOs, with caching, rate-limit handling and retries with backoff. It parses Miravia's European decimal format ("49,99") and works standalone or with Laravel. Requires PHP 8.5+. Tested with Pest, PHPStan level 8.

```bash
composer require deplox/miravia-sdk
```
