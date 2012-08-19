Here what we plan to add in 1.0 version of Padrino

* Rewrite Sinatra into `padrino-core`
* Port all Sinatra specs inside `padrino-core` we should ever be 100% compat.
* Rewrite Routing [#issue-742](https://github.com/padrino/padrino-framework/issues/747)
* Prevent mass assignments [#issue-905](https://github.com/padrino/padrino-framework/issues/905)
* Rewrite admin with twitter-bootstrap [#ref](https://github.com/WaYdotNET/padrino-framework)
* Remove all `class_eval` and `instance_eval`
* Everything should be inheritable (`helpers`,`routes`, `configurations`)
* Better than ever multithread support (especially with `jruby`)
* Rewrite mailer to use less patch.
* `Rendering` should be reused every where (ex.: inside a padrino-mailer or another app)

### Ideas? Thoughts?

Feel free to add yours here.