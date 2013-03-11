Configuring the logger to suit your needs is totally possible with Padrino.

The easiest way is to set the options in `config/boot.rb`, anytime before `Padrino.load!`.

`Padrino::Logger::Config[:development] = { :log_level => :devel, :format_datetime => " [%Y-%m-%d %H:%M:%S] ", :stream => :to_file }`

If you want to redefine your logger at a later stage in your app you will need to run `Padrino::Logger.setup!` right after your new logger settings.

*TODO: Explain the options.*

* @auto_flush      = options.has_key?(:auto_flush) ? options[:auto_flush] : true
* @level           = options[:log_level] ? Padrino::Logger::Levels[options[:log_level]] : Padrino::Logger::Levels[:debug]
* @log             = options[:stream]  || $stdout
* @log.sync        = true
* @format_datetime = options[:format_datetime] || "%d/%b/%Y %H:%M:%S"
* @format_message  = options[:format_message]  || "%s - %s %s"
* @log_static      = options.has_key?(:log_static) ? options[:log_static] : false
* @colorize_logging = options.has_key?(:colorize_logging) ? options[:colorize_logging] : true

[Implementation reference](https://github.com/padrino/padrino-framework/blob/master/padrino-core/lib/padrino-core/logger.rb).