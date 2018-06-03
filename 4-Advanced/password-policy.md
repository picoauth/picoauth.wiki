A password policy can be used to require certain complexity of user passwords.

## 1) Prepare the container.php for editing
Password policy configuration requires changes in the plugin's dependency container. See the section about [Customizing the dependency container](4-Advanced/the-dependency-container).

## 2) Setting up password policy constraints
Open the `config/PicoAuth/container.php` and scroll down to the Password policy configuration section. This is the default configuration:

```php
$container->share('PasswordPolicy', 'PicoAuth\Security\Password\Policy\PasswordPolicy')
    ->withMethodCall('minLength', [new RawArgument(8)]);
```

More constraints can be added by additional `withMethodCall` calls:
```php
$container->share('PasswordPolicy', 'PicoAuth\Security\Password\Policy\PasswordPolicy')
    ->withMethodCall('minLength', [new RawArgument(8)])
    ->withMethodCall('minNumbers', [new RawArgument(1)])
    ->withMethodCall('minUppercase', [new RawArgument(1)])
    ->withMethodCall('minSpecial', [new RawArgument(1)])
    ->withMethodCall('matches', [new RawArgument('/(?=^.{8,}$)/'), new RawArgument('Minimum length is 8 characters.')]);
```

Supported constraints are:
* `minLength` - shortest allowed password length
* `minNumbers` - a minimum amount of numbers contained in a password
* `minUppercase` - a minimum amount of upper case letters contained in a password
* `minSpecial` - a minimum number of special characters contained in a password
* `matches` - a regular expression that the password must match, with a message that will be presented if the condition fails

### Using an alternative enforcer
An alternative password policy enforcer can be used by providing an implementation of `PicoAuth\Security\Password\Policy\PasswordPolicyInterface` and adding it to the container definition.
