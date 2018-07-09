The module providing authentication with local user accounts is called `LocalAuth` and its configuration is located in `config/PicoAuth/LocalAuth.yml`. It can contain general configuration options, same as definition of user accounts.

## Registered routes
* `/login` - a login form
* `/register` - a registration form (see [Registration](#registration))
* `/account` - a password change form (see [Password change](#password-change))
* `/password_reset` - a password reset form (see [Password reset via email](#allowing-password-reset-via-email))

# Defining user accounts
The simplest way to define users is using the following syntax. The only required property that each record in `users` should have is `pwhash`, which is bcrypt by default.
```yaml
users: 
  user1:
    pwhash: $2y$10$qi5Xz.39w3pvPw2k4BvanudOoelF/Li6necs1DoQUKFRLecvYpdKG
  user2:
    pwhash: $2y$10$KMWh.9YkxhhNqoMRBmNU5OnlerVSIJbmIckenlW.Llsa8a9G8wd32
    groups: [ employee ]
```
The `groups` attribute is optional, as every user is automatically a member of the `default` group.

## Other user parameters that can be specified

* `encoder` - Password hashing algorithm used to interpret the `pwhash` property. The default is `bcrypt`, also available: `argon2i`, `plain`, others can be added (see bellow).
* `pwreset` - If set to `true`, the user will be requested to set a new password on the next login.
* `email` - An email address that will be used to send password reset message to if password reset is enabled.
* `displayName` - An alternative name for displaying, the theme template can prefer this version and use `id` as a fallback if not set
* `attributes` - Any user-defined attributes that can then be accessed in Pico template (e.g. profile picture URL). 

```yaml
attributes:
  img: https://i.imgur.com/eiqj2hk.jpg
```

# Registration
Registering new accounts is by default disabled. To enable it, set `enabled: true` under the `registration` section. Make sure that the path `config/PicoAuth` is writeable - the user files will be saved in `config/PicoAuth/users` directory. Read more about how to set up [[Write permissions|write-permissions]].

```yaml
registration:
  enabled: false
  nameLenMin: 3          # Minimum allowed length of a user name
  nameLenMax: 16         # Maximum allowed length of a user name
  maxUsers: 10000        # Maximum number of registered accounts in the system
```

# Password change
Option for logged in users to change their password. Disabled by default. Same as for registrations, [Write permissions](1-setup/write-permissions) must be configured.
```yaml
accountEdit:
  enabled: false
```

# Allowing password reset via email
If enabled, a user can request a password reset link to be sent to the email specified during a registration. This option is by default disabled. Enabling it requires [[Write permissions|write-permissions]] to be configured.

Mail sender must be configured for this function to work - see [[Setting up mail|advanced-configuration]].

```yaml
passwordReset:
  enabled: true
  emailSubject: "%site_title% - Password Reset"
  emailMessage: "Hello,\n\nVisit the link to reset your password to %site_title%.\n\nReset URL:\n%url%"
  tokenIdLen: 10        # Number of random bytes that make the reset token identifier
  tokenLen: 50          # Number of random bytes that make the reset token body
  tokenValidity: 7200   # Validity of the password reset link (seconds)
  resetTimeout: 3600    # Length of the reset session once a valid reset link is visited (seconds)
```

Fields `emailSubject` and `emailMessage` can contain Pico placeholders (like `%site_title%` or `%base_url%`). Additionally, `emailMessage` must contain a special `%url%` placeholder, which will be replaced with a full reset URL.

# Password storage options
The default password hashing algorithm can be specified using the global `encoder` key. This algorithm is used every time the user record does not have an own `encoder` parameter set and is also used for new accounts. This can be set to `argon2i` if using PHP 7.2 with Argon2i support. Other algorithms and all algorithm parameters (like bcrypt cost) can be set in the [[Dependency container|the-dependency-container]].

If the `passwordRehash` is enabled under the `login` section, a user's password is rehashed on login if it either doesn't use the preferred algorithm set in the global `encoder` settings, or if the parameters of the algorithm had changed since the current hash was created.

```yaml
encoder: bcrypt
login:
  passwordRehash: true
```