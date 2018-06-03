Rate limiting can be used to limit the maximum number of critical operations (bad login attempts, password reset requests, registrations, ...) to prevent brute-force attacks or system flooding. The configuration is located in `config/PicoAuth/RateLimit.yml`.

## Enable/disable rate limiting
Rate limiting can be enabled or disabled in the main configuration file of Pico (`config/config.yml`), under the key `rateLimit` in the `PicoAuth` properties:

```yaml
PicoAuth:
  rateLimit: true
```
Enabling it requires [Write permissions](1-setup/write-permissions) to be configured.

## Rate limiting parameters
Rate limiting parameters can be configured in `config/PicoAuth/RateLimit.yml`. Actions can be usually limited by 2 limit types - limit per IP subnet and limit per the entity the action was performed on. This will be explained on the example of the login rate limit:

```yaml
actions:
  login:
    ip:
      count: 100
      counterTimeout: 43200
      blockDuration: 900
      netmask_IPv4: 32
      netmask_IPv6: 64
    account:
      count: 20
      counterTimeout: 43200
      blockDuration: 900
```
This would mean that:
* 1 IPv4 address or /64 subnet of IPv6 can submit 100 incorrect login attempts (for any combination of user name and password).
* 20 incorrect login attempts can be made on a specific user account.
* After any of the limits is reached, the IP or the account will be blocked for 900 seconds.
* Alternatively, if 43200 seconds passes from the last attempt and the limit is not reached, the internal counter is reset.

### Supported actions for rate limiting
Here is the list of actions and rate limit types that can be applied on them:

* `login` - `ip`, `account` - number of incorrect login attempts
* `passwordReset` - `ip`, `email` - number of password reset requests
* `registration` - `ip` - number of registered accounts
* `pageLock` - `ip` - number of incorrect attempts for page unlock

### Providing custom error message
A custom error message can be provided in the `errorMsg` attribute. Such a message can contain place holder strings that will be replaced with the details about the reached limit:

* `%cnt%` - The maximum number of actions that is allowed.
* `%min%` - An amount of minutes of the block duration.

The custom error message can be seen for example in the `passwordReset` limit:
```
  passwordReset:
    email:
      count: 3
      counterTimeout: 86400
      blockDuration: 86400
      errorMsg: 'Maximum of %cnt% reset emails were sent, check your inbox.'
```

## The default configuration
The default configuration for rate limiting is located in `/src/Storage/Configurator/RateLimitConfigurator.php`. The default values are populated per action.  That means if you'd want to keep defaults only for the `login` action and deactivate rate limiting for all other actions, the configuration file would look like this:

```
actions:
  passwordReset: []
  registration: []
  pageLock: []
```

## Storage options
By default, the data files for rate limiting are being saved as a php-serialized text files into `config/PicoAuth/data` directory. The performance may not be sufficient for thousands of records. However, it is possible to use SQLite 3 for this storage if `sqlite3` PHP module is available. To use this option, modify [the dependency container configuration](4-Advanced/the-dependency-container) and replace `RateLimitFileStorage` with `RateLimitSqliteStorage`.