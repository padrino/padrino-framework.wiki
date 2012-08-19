Here what we plan to add in 1.0 version of Padrino

* Rewrite Sinatra into `padrino-core` _(remove sinatra dependency)_
* Port all Sinatra specs inside `padrino-core` we should ever be 100% compat with `sinatra`.
* Rewrite Routing _(remove http_router dependency)_ [#issue-742](https://github.com/padrino/padrino-framework/issues/747)
* Prevent mass assignments [#issue-905](https://github.com/padrino/padrino-framework/issues/905)
* Rewrite admin with twitter-bootstrap [#ref](https://github.com/WaYdotNET/padrino-framework)
* Remove all `class_eval` and `instance_eval`
* Everything should be inheritable (`helpers`,`routes`, `configurations`)
* Better than ever multithread support (especially with `jruby`)
* Rewrite mailer to use less patch.
* `Rendering` should be reused every where (ex.: inside a padrino-mailer or another gem)
* Rewrite `reloading` logic.
* Rewrite `logger`.
* Wizard for generators
* Ruby 1.9+ Only

### Goals

* Be 100% compat with current `0.10.x` apps
* Be 100% compat with vanilla `sinatra`
* Less dependencies
* More robust
* DSL or classic style
* Multithreading by default
* Be the faster ruby framework

### Ideas? Thoughts?

* Support only Ruby 1.9 (mri,jruby,rbx etc...)
* 1.9 coding style

Feel free to add yours here.