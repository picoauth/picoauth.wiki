The module providing OAuth 2.0 sign is called `OAuth` and its configuration is located in `config/PicoAuth/OAuth.yml`. The main purpose of this file is to configure OAuth 2.0 service providers.

PicoAuth uses PHP League's [OAuth 2.0 Client](https://github.com/thephpleague/oauth2-client). To enable authentication using a specific service you must first install a Service provider for such a service (see a list of [official providers](https://github.com/thephpleague/oauth2-client/blob/master/docs/providers/league.md) and [third party providers](https://github.com/thephpleague/oauth2-client/blob/master/docs/providers/thirdparty.md)) or alternatively use a `GenericProvider` which uses Bearer token authentication. Both methods are shown in the example bellow:

## 1) Register an application by the OAuth 2.0 provider
First, you need to register a new application by the provider you are going to use in order to obtain `clientId` and `clientSecret`. The exact process differs from provider to provider, it should be described in a documentation of the particular service. Use the following:

* Authorization Grant:	`authorization code` (this is often implicit)
* Callback URL: `https://www.YourPicoSite.com/oauth_callback`

The callback url is customizable, it can be customized by adding `callbackPage: custom_callback` to the `OAuth.yml`.
Note: If your Pico installation does not have `rewrite_url` enabled, some providers may not accept callback url as `/?oauth_callback` and enabling url rewriting would be required.

## 2) Configure the provider in OAuth.yml

### A) Using an existing service provider class
See if the provider you are going to use is listed either in the [official providers](https://github.com/thephpleague/oauth2-client/blob/master/docs/providers/league.md) or in the [third party providers](https://github.com/thephpleague/oauth2-client/blob/master/docs/providers/thirdparty.md) of the PHP League's OAuth client. If it is present, install it using composer in your Pico project. The example bellow will use a provider for [Gitlab.com by Omines](https://github.com/omines/oauth2-gitlab).

```
composer require omines/oauth2-gitlab
```

Note the provider class that will become available after the installation. For the example it is `\Omines\OAuth2\Client\Provider\Gitlab`. Now the provider can be configured in the `config/PicoAuth/OAuth.yml`:

```yaml
providers:
  Gitlab:
    provider: '\Omines\OAuth2\Client\Provider\Gitlab'
    options:
      clientId: 'enter_client_id_from_step_1'
      clientSecret: 'enter_client_secret_from_step_1'
```

### B) Using the GenericProvider
Many providers that use Bearer token authorization for the identity endpoint will work with the GenericProvider class (inluded in the League's OAuth client) and therefore without the need of requiring additional packages (for example when composer is not available). When the `provider` attribute is omitted, PicoAuth will automatically assume `\League\OAuth2\Client\Provider\GenericProvider`. Note that you need to specify all 3 required OAuth endpoints. The same functionality as in the step A can be achieved using:

```yaml
providers:
  Gitlab:
    options:
      clientId: 'enter_client_id_from_step_1'
      clientSecret: 'enter_client_secret_from_step_1'
      urlAuthorize: 'https://gitlab.com/oauth/authorize'
      urlAccessToken: 'https://gitlab.com/oauth/token'
      urlResourceOwnerDetails: 'https://gitlab.com/api/v4/user'
```

## 3) Additional configuration

### Attribute mapping
This can be used to map some attributes from the provider user info response to the user instance in PicoAuth. For example if the provider returns the following information about the user:
```json
{
  "username": "john_smith",
  "name": "John Smith",
  "avatar_url": "http://provider/user/avatar/1554.jpg",
}
```
It can configured using this `attributeMap` option:
```yaml
    attributeMap:
      userId: username
      displayName: name
      img: avatar_url
```
* If the user object contained nested structures, they can be accessed using the dot notation like `user.name`.
* `userId` and `displayName` have a special meaning to PicoAuth.
  * `userId` is the user identifier used to match user-based access rules. It can be displayed in Twig template using `{{ auth.user.id }}`
  * `displayName` can be displayed in Twig template using `{{ auth.user.displayname }}`
  * Any other attribute can be displayed using `{{ auth.user.getAttribute("img") }}`

### Defining default properties
Default groups and default attributes can be specified for each provider:
```yaml
    default:
      groups: [ providerSpecificGroup ]
      attributes:
        img: '/img/default-avatar.jpg'
```

## 4) Selecting the provider on login
If using the default PicoAuth template, a button will automatically appear on the `/login` page for each provider that has been configured. 