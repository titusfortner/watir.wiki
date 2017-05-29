Don't reference `:remote` any longer.

First parameter is always the browser name: `:firefox`, `:ff`, `:chrome`, `:ie`, `:internet_explorer`, `:edge`, `:microsoft_edge`, `:phantomjs`

Second parameter is a Hash

Allowed keys:
* `:listener` with value that is an instance of `Selenium::WebDriver::Support::BlockEventListener` or `Selenium::WebDriver::Support::AbstractEventListener`
* `:http_client` with value that is an instance of a subclass of `Selenium::WebDriver::Remote::Http::Common` or a `Hash`
  * `:open_timeout`
  * `:read_timeout`
  * `:timeout`
  * `:proxy`
* `:url` with value that is an instance of `URI::HTTP` or `String`, including port and path information to the desired selenium server
* `:proxy` with value that is an instance of `Selenium::WebDriver::Proxy`
* `:driver_opts` with value that is an instance of a `Hash`
  * `:path`
  * `:host`
  * `:port`
  * `:args`
  * various driver specific values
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
