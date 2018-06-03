Some components of the PicoAuth plugin require write permissions in order to function properly. All function that require write access are disabled in the default plugin configuration. This page provides a summary of write permissions for the functions that require it.

## User accounts - permissions
The following rights are required, if one of the following is enabled: **user registration**, **password reset**, **password change**:
* Write access to `config/PicoAuth/users` or write access to `config/PicoAuth` to create the `users` directory.
* Write access to the configuration file `config/PicoAuth/LocalAuth.yml`.

Additionaly, if **password reset** is enabled:
* Write access to `config/PicoAuth/data` or write access to `config/PicoAuth` to create the `data` directory.

## Rate limiting - permissions
If **rate limiting** is enabled, requires the following permissions:

* Write access to `config/PicoAuth/data` or write access to `config/PicoAuth` to create the `data` directory.
