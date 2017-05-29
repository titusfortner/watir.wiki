Don't reference `:remote` any longer.
Don't have to initialize `Selenium::WebDriver::Remote::Capabilities` in order to use Watir
Don't have to initialize `Selenium::WebDriver::Remote::Http::Default` in order to set client timeout

First parameter is always the browser name: `:firefox`, `:ff`, `:chrome`, `:ie`, `:internet_explorer`, `:edge`, `:microsoft_edge`, `:phantomjs`

Second parameter is a `Hash` with Allowed keys:
* `:listener` (`Selenium::WebDriver::Support::BlockEventListener` or `Selenium::WebDriver::Support::AbstractEventListener`)
* `:http_client` (subclass of `Selenium::WebDriver::Remote::Http::Common` or a `Hash`)
  * `:open_timeout`
  * `:read_timeout`
  * `:proxy` (`Selenium::WebDriver::Proxy`)
* `:url` (`URI::HTTP` or `String`); includes full port and path information to the desired selenium server
* `:driver_opts` (`Hash`)
  * `:path`
  * `:port`
  * `:args` ([`String`])
  * various driver specific values (to generate `:args`)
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