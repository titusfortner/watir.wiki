Don't reference `:remote` any longer.

First parameter is always the browser name: `:firefox`, `:ff`, `:chrome`, `:ie`, `:internet_explorer`, `:edge`, `:microsoft_edge`, `:phantomjs`

Second parameter is a Hash

Allowed keys:
* `:listener` (`Selenium::WebDriver::Support::BlockEventListener` or `Selenium::WebDriver::Support::AbstractEventListener`)
* `:http_client` (subclass of `Selenium::WebDriver::Remote::Http::Common` or a `Hash`)
  * `:open_timeout`
  * `:read_timeout`
  * `:proxy` (`Selenium::WebDriver::Proxy`)
* `:url` (`URI::HTTP` or `String`); includes full port and path information to the desired selenium server
* `:proxy` with value that is an instance of 
* `:driver_opts` (`Hash`)
  * `:path`
  * `:host`
  * `:port`
  * `:args` ([`String`])
  * various driver specific values (to generate `:args`
* `:browser_opts` with value that is a hash
  * `:version`
  * `:platform`
  * `:accept_insecure_certs`
  * `:page_load_strategy`
  * `:accessibility_checks`
  * `:profile`
  * `:implicit_timeout`
  * `:page_load_timeout`
  * `:script_timeout`
  * `:binary`
  * `:args`
  * `:prefs`
  * `:options` (Chrome only)
  * `:emulation` (Chrome only)
  * `:extensions` (Chrome only)
  * `:encoded_extensions` (Chrome only)
  * `:log` (Firefox Only)