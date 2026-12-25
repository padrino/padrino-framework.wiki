# Roadmap for Padrino 1.0 - 2026 Edition

*Written in March 2026, replacing the original 2013 roadmap; checked against what has merged on 25 December 2026.*

**The current plan is in the issues: [Roadmap to 1.0: overview](https://github.com/padrino/padrino-framework/issues/2449), with a checklist for each area.** This page keeps the March list.

See [[Detailed 1.0 Analysis 2026]] for the analysis behind it.

Padrino 1.0 represents a stable, modern, production-ready release. The core framework (routing, rendering, reloading, logger) is already solid. What remains is cleanup, a real auth story, and admin modernization.

## Core

- [x] Replace http_router with custom PathRouter
- [x] Mass assignment protection (`ParamsProtection` with type coercion)
- [x] Rewrite reloading logic (mtime-based, dependency-tracked)
- [x] Rewrite logger (thread-safe, colorized, benchmarking)
- [x] Rendering reusable across core, helpers, and mailer
- [x] Sinatra 4 and Rack 3 compatibility
- [x] Ruby 4.0 compatibility
- [x] Rubocop compliance and code modernization
- [x] Extract `Padrino::Auth` from admin into a reusable module ([#2522](https://github.com/padrino/padrino-framework/pull/2522))
- [x] Token-based auth for API apps, as a guide ([docs#218](https://github.com/padrino/padrino-docs/pull/218))
- [x] Document auth integration paths (OmniAuth, Rodauth, JWT) ([docs#218](https://github.com/padrino/padrino-docs/pull/218), [docs#220](https://github.com/padrino/padrino-docs/pull/220), [docs#230](https://github.com/padrino/padrino-docs/pull/230))
- Not planned: simplify controller routing syntax ([#747](https://github.com/padrino/padrino-framework/issues/747)); the short form `get :name, '/path'` already works
- [x] API surface review: dead settings and methods deprecated in 0.19 and removed on master ([#2555](https://github.com/padrino/padrino-framework/pull/2555), [#2641](https://github.com/padrino/padrino-framework/pull/2641), [#2642](https://github.com/padrino/padrino-framework/pull/2642), [#2648](https://github.com/padrino/padrino-framework/pull/2648))

## Admin

- [x] Bootstrap-based admin with CRUD generation
- [x] Role-based access control DSL
- [x] Account model with BCrypt (11 ORM variants)
- [ ] Upgrade Bootstrap 3 → Bootstrap 5 (3.4.1 since 0.18: [#2401](https://github.com/padrino/padrino-framework/pull/2401))
- [x] Drop LESS and CoffeeScript ([#2401](https://github.com/padrino/padrino-framework/pull/2401))
- [ ] Modernize login views and Account generator (the Account generator is done: [#2496](https://github.com/padrino/padrino-framework/pull/2496))
- [x] Fix admin locale issue ([#2242](https://github.com/padrino/padrino-framework/issues/2242))

## Generators

- [x] Support for `--api`, `--tiny`, `--lean` project modes
- [x] HTTP server selection (Puma, etc.)
- [x] Remove dead JS libraries (Dojo, Prototype, MooTools, Ext Core) ([#2324](https://github.com/padrino/padrino-framework/pull/2324), [#2508](https://github.com/padrino/padrino-framework/pull/2508))
- [x] Remove Compass stylesheet support ([#2324](https://github.com/padrino/padrino-framework/pull/2324))
- [x] Prune unmaintained ORM adapters; Active Record, Sequel and Mongoid remain ([#2320](https://github.com/padrino/padrino-framework/pull/2320), [#2324](https://github.com/padrino/padrino-framework/pull/2324), [#2402](https://github.com/padrino/padrino-framework/pull/2402), [#2410](https://github.com/padrino/padrino-framework/pull/2410))

## Compatibility

- [x] Sinatra 4, Rack 3, Ruby 3.x/4.0, JRuby
- Changed: the minimum Ruby follows Sinatra's, today 2.7.8

## Docs and Site

- [x] New website at padrinorb.com
- [x] Update docs for 0.16.x features (ParamsProtection, Rack 3, Sinatra 4) ([docs#214](https://github.com/padrino/padrino-docs/pull/214), [docs#223](https://github.com/padrino/padrino-docs/pull/223))
- [x] Auth guides (session-based, token-based, third-party integration) ([docs#218](https://github.com/padrino/padrino-docs/pull/218), [docs#219](https://github.com/padrino/padrino-docs/pull/219), [docs#220](https://github.com/padrino/padrino-docs/pull/220), [docs#230](https://github.com/padrino/padrino-docs/pull/230))
- [ ] Migration guide from 0.15.x → 1.0
- [x] Triage and close stale issues

## Goals

- Fewer dependencies (already ~8 runtime gems — maintain this)
- More robust (Sinatra 4 + Rack 3 + Ruby 4.0 — already there)
- Coherent auth story out of the box
- Be the fastest lightweight Ruby framework (publish benchmarks)
- Support every Ruby that Sinatra supports, from 2.7.8 to 4.0, and JRuby

## What's Out of Scope

- Ractor support (ecosystem too immature)
- Building Devise-for-Padrino (lightweight + extensible is the goal)
- Custom ORM layer (ORM-agnostic is a feature)


-------------

## Original Plan 

Here was the original plan for Padrino 1.0:

* [x] [Use pendragon and remove http-router](https://github.com/padrino/padrino-framework/issues/1339)
   * [Simplify routing syntax](https://github.com/padrino/padrino-framework/issues/747)
* [x] Prevent mass assignments [#issue-905](https://github.com/padrino/padrino-framework/issues/905)
* [ ] Rewrite admin with twitter-bootstrap [#ref](https://github.com/WaYdotNET/padrino-framework)
  - [ ] [Enhanced roadmap features](https://github.com/padrino/padrino-framework/issues/1154)
* [ ] Better than ever multithread support (especially with `jruby`)
* [ ] Rewrite mailer to use less patch.
* [ ] `Rendering` should be reused every where (ex.: inside a padrino-mailer or another gem)
* [ ] Rewrite `reloading` logic (forked reloader).
* [ ] Rewrite `logger`

### Docs and Site

 * [x] New website which actually uses [padrino-docs](https://github.com/padrino/padrino-docs)
   * [x] Updated website design
 * [ ] Document all the missing stuff from newer releases
   * [ ] Check [this issue](https://github.com/padrino/padrino-docs/issues/98)

### Goals

* Less dependencies
* More robust
* Be the faster ruby framework

### Ideas? Thoughts?

* [x] Support only Ruby 3.4 (mri,jruby,rbx etc...)
* [x] Ruby 3.0 coding style

Feel free to add yours here.