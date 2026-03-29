# Roadmap for Padrino 1.0 - 2026 Edition

*Updated March 2026 — replaces the original 2013 roadmap*

See [[Detailed 1.0 Analysis 2026]] for full details.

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
- [ ] Extract `Padrino::Auth` from admin into a reusable module
- [ ] Add token-based auth option for API apps
- [ ] Document auth integration paths (OmniAuth, rodauth, JWT)
- [ ] Simplify controller routing syntax ([#747](https://github.com/padrino/padrino-framework/issues/747))
- [ ] API surface review — deprecate dead settings/methods before semver lock

## Admin

- [x] Bootstrap-based admin with CRUD generation
- [x] Role-based access control DSL
- [x] Account model with BCrypt (11 ORM variants)
- [ ] Upgrade Bootstrap 3 → Bootstrap 5
- [ ] Drop LESS and CoffeeScript
- [ ] Modernize login views and Account generator
- [ ] Fix admin locale issue ([#2242](https://github.com/padrino/padrino-framework/issues/2242))

## Generators

- [x] Support for `--api`, `--tiny`, `--lean` project modes
- [x] HTTP server selection (Puma, etc.)
- [ ] Remove dead JS libraries (Dojo, Prototype, MooTools, Ext Core)
- [ ] Remove Compass stylesheet support
- [ ] Prune unmaintained ORM adapters (Mongomatic, Ripple, etc.)

## Compatibility

- [x] Sinatra 4, Rack 3, Ruby 3.x/4.0, JRuby
- [ ] Bump minimum Ruby to 3.1+ (2.7 is EOL)

## Docs and Site

- [x] New website at padrinorb.com
- [ ] Update docs for 0.16.x features (ParamsProtection, Rack 3, Sinatra 4)
- [ ] Auth guide (session-based, token-based, third-party integration)
- [ ] Migration guide from 0.15.x → 1.0
- [ ] Triage and close stale issues

## Goals

- Fewer dependencies (already ~8 runtime gems — maintain this)
- More robust (Sinatra 4 + Rack 3 + Ruby 4.0 — already there)
- Coherent auth story out of the box
- Be the fastest lightweight Ruby framework (publish benchmarks)
- Support only Ruby 3.1+ (MRI, JRuby)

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