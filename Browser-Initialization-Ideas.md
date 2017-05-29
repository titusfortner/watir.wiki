Don't reference `:remote` any longer.

First parameter is always the browser name: `:firefox`, `:ff`, `:chrome`, `:ie`, `:internet_explorer`, `:edge`, `:microsoft_edge`, `:phantomjs`

Second parameter is a Hash
Allowed keys:
* `:listener` with value that is an instance of `Selenium::WebDriver::Support::BlockEventListener` or `Selenium::WebDriver::Support::AbstractEventListener`
* `:http_client` with value that is an instance of a subclass of `Selenium::WebDriver::Remote::Http::Common`
* `:url` with value that is an instance of `URI::HTTP` or `String`, including port and path information to the desired selenium server
* `:driver_opts` with value that is a Hash (:path, :host, :port, :args) + driver specific values
* `:browser_opts` with value that is a hash
  * `:browser_version`
  * `:platform_name`
  * `:platform_version`
  * `:accept_insecure_certs`
  * `:page_load_strategy`
  * `:proxy`
  * `:remote_session_id`
  * `:accessibility_checks`
  * `:device`
  * `:profile`
  * `:timeouts`
    * `:implicit`
    * `:page_load`
    * `:script`
  * `:chrome_opts`
    * `:binary`
    * `:args`
    * `:prefs`
    * `:options`
    * `:emulation`
    * `:extensions`
    * `:encoded_extensions`
  * `:firefox_opts`
    * `:binary`
    * `:args`
    * `:profile`
    * `:log`
    * `:prefs`
