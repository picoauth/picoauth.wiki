PicoAuth uses Symfony Session Component for its session management. An alternative session manager can be used if an adapter is provided for it that implements `PicoAuth\Session\SessionInterface`. Session management configuration is described in the following steps.

## 1) Prepare the container.php for editing
Session managment configuration requires changes in the plugin's dependency container. See the section about [Customizing the dependency container](4-Advanced/the-dependency-container).

## 2) Changing SessionStorage options
Session configuration is located in `config/PicoAuth/container.php` under the Session management configuration section. Documentation about the session configuration can be found in the [Symfony Session Docs](https://symfony.com/doc/current/components/http_foundation/session_configuration.html) and [PHP Documentation about sessions](https://secure.php.net/session.configuration). The session parameters that are included by default are:

* `cookie_lifetime` - `0` - session cookie lifetime until the browser is closed 
* `gc_maxlifetime` - `7200` - activity time out of the session is set to 2hrs
* `name` - `Pico` - session cookie name
* `cookie_httponly` - `1` - session cookie not readable from 
* `cookie_secure` - `0` - **set to `1` if using HTTPS**