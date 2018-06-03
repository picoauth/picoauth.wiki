Enabling logging in PicoAuth is recommended for monitoring any potential errors, intrusion attempts, interesting events and debugging information.

## 1) Prepare the container.php for editing
Cache configuration requires changes in the plugin's dependency container. See the section about [Customizing the dependency container](4-Advanced/the-dependency-container).

## 2) Installing the logger implementation
PicoAuth can use any logger implementation adhering to the `Psr\Log\LoggerInterface`. Select the implementation you want to use and require it using composer in your Pico installation.

Example:
```
composer require monolog/monolog
```

## 3) Add the logger driver to the container.php
Open the `config/PicoAuth/container.php` and scroll down to the Logger configuration section. Insert the Fully-Qualified Class Name of the adapter under the `logger` key in the container definition.

```php
$log = new \Monolog\Logger('name');
$log->pushHandler(...); // Configure the logger
$container->share('logger', $log);
```

## 4) Customize logging origins
Every class with support of logging will have `->withMethodCall('setLogger', ['logger'])` statement in the container definition. To disable logging from a particular class, this call can be removed. It can be also used to provide different logger instances to different parts of the application.

## Logged events
| Event origin | Level | Description |
| -------- | -------- | -------- |
| LocalAuth   | Notice   | Invalid login attempt |
| LocalAuth - PasswordReset   | Info   | Password reset email sent |
| LocalAuth - PasswordReset   | Info   | Valid reset link visited |
| LocalAuth - PasswordReset   | Info   | Completed password reset |
| LocalAuth - PasswordReset   | Warning   | Invalid reset token |
| LocalAuth - PasswordReset   | Critical   | Sending mail but no mailer is set |
| LocalAuth - PasswordReset   | Critical   | Mailer error |
| LocalAuth - Registration   | Info   | New registration |
| LocalAuth - Registration   | Warning   | On each 10% of the maximum users count |
| OAuth | Notice   | OAuth2 error response code |
| OAuth | Warning   | OAuth2 response state mismatch |
| OAuth | Critical   | OAuth2 IdentityProviderException |
| RateLimit | Notice   | Rate limit reached |
| PicoAuthPlugin | Info   | Successful login via any authenticator |
| PicoAuthPlugin | Warning   | Any submission with wrong CSRF token |
| PicoAuthPlugin | Critical   | An exception from any module |