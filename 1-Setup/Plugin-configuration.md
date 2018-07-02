The generic configuration of the plugin is located in the Pico configuration file `config/config.yml` under the name of the plugin: `PicoAuth`.

## Configuration options

* **Enabled plugin modules** - Key `authModules` is an array with the names of the modules that should be registered. The configuration bellow enables all available modules:
```yaml
PicoAuth:
    authModules: [ LocalAuth, OAuth, PageACL, PageLock ]
```

* **Rate limiting** - Key `rateLimit` (boolean value) can be used to enable/disable rate limiting in modules that utilize it. Read more in the [[Rate limiting|rate-limiting]] section. The default value is: `rateLimit: true`.

* **Debug mode** - Key `debug` (boolean value) can be used to enable/disable debug mode, which will display error details of critical errors in the module execution. This should not be enabled on a page that is publicly accessible, as it can lead to information disclosure about the Pico installation (e.g. full server path).

* **Page array altering** - Key `alterPageArray` (boolean value). If enabled, pages with restricted access will be removed from Pico's page array and won't appear in the menus (if the used template is using Pico's page array to show menu items).

* **Redirection options**
```yaml
    afterLogin: "index"           # Pico page URL to redirect to after successful login
    afterLogout: "index"          # Pico page URL to redirect to after logout
```

### Session-related options
* **Session interval** - Key `sessionInterval` (non-negative integer or `false`) can be used to configure a regeneration of the session ID on specified intervals. If set to a non-negative integer, the session ID will be regenerated as soon as the specified interval (in seconds) is reached. Can be disabled by setting the value to `false`. The default value is 900 (15 minutes).

* **Session idle timeout** - Key `sessionIdle` (non-negative integer or `false`) can be used to invalidate the session after a specified inactivity period. If set to a non-negative integer, the session will be invalidated after the specified idle period (in seconds). Can be disabled by setting the value to `false`. The default value is 3600 (1 hour).

* **Session absolute timout** - Key `sessionTimeout` (non-negative integer or `false`) can be used to set the maximum session lifetime. If set to a non-negative integer, the session will be invalidated after its lifetime is greater or equal to specified duration (in seconds) is reached. Can be disabled by setting the value to `false`. The default value is 7200 (2 hours).

## The default configuration
These are the default options, that are applied implicitly without a need of being present in the configuration file.

```yaml
PicoAuth:
    authModules: [ Installer ]
    rateLimit: true
    debug: false
    alterPageArray: false
    sessionInterval: 900
    sessionIdle: 3600
    sessionTimeout: 7200
    afterLogin: "index"
    afterLogout: "index"
```