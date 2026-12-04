# Changelog

## [1.2.0](https://github.com/launchdarkly/ruby-server-sdk-otel/compare/1.1.3...1.2.0) (2026-12-04)


### Features

* Use the environment ID from the evaluation series context ([#40](https://github.com/launchdarkly/ruby-server-sdk-otel/issues/40)) ([b1cc004](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/b1cc004f3a40ce0ac51a6bbbfa3977f78b6849f4))

## [1.1.3](https://github.com/launchdarkly/ruby-server-sdk-otel/compare/1.1.2...1.1.3) (2026-11-20)


### Bug Fixes

* Bump minimum to ruby 3.1 ([#31](https://github.com/launchdarkly/ruby-server-sdk-otel/issues/31)) ([d616911](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/d616911908984828e24cd972776ff84224102c70))

## [1.1.2](https://github.com/launchdarkly/ruby-server-sdk-otel/compare/1.1.1...1.1.2) (2026-06-04)


### Bug Fixes

* Loosen launchdarkly-server-sdk constraint to ~&gt; 8.4 ([#25](https://github.com/launchdarkly/ruby-server-sdk-otel/issues/25)) ([160c165](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/160c165d928b87ada6fcc53614953ede6054884f))

## [1.1.1](https://github.com/launchdarkly/ruby-server-sdk-otel/compare/1.1.0...1.1.1) (2025-10-29)


### Bug Fixes

* Loosen overly restrict opentelemetry-sdk versioning to allow v1 ([#15](https://github.com/launchdarkly/ruby-server-sdk-otel/issues/15)) ([064958d](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/064958dabca3c8fd79da5914bde8f557fd561535)), closes [#14](https://github.com/launchdarkly/ruby-server-sdk-otel/issues/14)

## [1.1.0](https://github.com/launchdarkly/ruby-server-sdk-otel/compare/1.0.0...1.1.0) (2025-10-17)


### Features

* update tracing hook to latest semantic conventions ([ad64efd](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/ad64efd54baa5c82b104d944c1abc1e774f59fd8))


### Bug Fixes

* correct indentation and remove trailing whitespace ([e29c0cc](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/e29c0ccf6ee01af8ab2e94ea3371c517419c3a07))
* correct indentation in test contexts for Rubocop ([b25c8eb](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/b25c8eb651805d140dea21d6c11b1c8f048c1d0b))
* initialize logger before validating environment_id ([1b1c486](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/1b1c4864fa8c4051e5109817fac6fc5a27555633))

## 1.0.0 (2024-04-05)


### Features

* Add tracing hook implementation ([#1](https://github.com/launchdarkly/ruby-server-sdk-otel/issues/1)) ([420630e](https://github.com/launchdarkly/ruby-server-sdk-otel/commit/420630e50c00cdfd17ccabd5e34b0b3744b5fe63))

## Change log

All notable changes to the LaunchDarkly Ruby OTEL library will be documented in this file. This project adheres to [Semantic Versioning](http://semver.org).
