# 1) Plugin installation

## Installation using composer

If your Pico CMS has been installed using composer (using `composer create-project picocms/pico-composer`), PicoAuth plugin can be easily installed by running the following command in the root of your Pico installation.

```
composer require picoauth/picoauth
```

## Installation without composer

Installing PicoAuth plugin without composer is not recommended as it makes it difficult to receive updates. It can be used for example to try out the plugin if composer is not available. Such an installation can be done by extracting the plugin archive including the dependencies (get the release archive from the [Releases page](https://github.com/picoauth/picoauth/releases)) to the `plugins/` directory of your Pico CMS installation so the files of the plugin will be located under `plugins/PicoAuth/`.

# 2) Plugin configuration
After the plugin is present, navigate to PicoAuth installer on `https://www.YourPicoSite.com/?PicoAuth`. It will check your server configuration and walk you through a selection of components you want to include. After the plugin is configured, you can start using the selected modules - a guide for each of them is on separate pages:

* LocalAuth
* OAuth
* PageACL
* PageLock

# PicoAuth security
The level security of security depends on a proper configuration. The following points should be considered:

* Config files and Content files not accessible
  * Default Pico directory structure has content and config directory inside of the web server root and relies on .htaccess configuration for access restriction to these locations. We recommend moving both directories to a location outside of the web root. After they are moved, change `content_dir` in Pico's `config.yml` and 2nd argument in Pico constructor in `index.php`. If you don't have non-webroot locations available, make sure access to these directories and their contents is not allowed and directory listing is disabled.
* Website over HTTPS only
  * None of PicoAuth modules can provide sufficient security if the traffic is interceptable over a non-encrypted channel.
* Correct session configuration
  * Adjust session intervals in the [[Plugin configuration|plugin-configuration]] and refer also to the [[Session parameters|4-Advanced/session-parameters]] page.
* Enable rate limiting
  * Provides brute-force prevention on login forms and other critical actions. Refer to the [[Rate limiting|rate-limiting]] page.
* Enable logging
  * Allows monitoring of interesting events and troubleshooting configuration errors. Refer to the [[Set up logging|set-up-logging]] page.
