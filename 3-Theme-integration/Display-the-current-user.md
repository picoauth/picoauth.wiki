PicoAuth variables are accessible form the Twig template under the prefix `auth`. The current user can be accessed under `auth.user`. This variable is always set, the authentication flag is under `auth.user.authenticated`. Other varialbes include:
* `auth.user.id` - user identifier, always set if authenticated, otherwise `null`
* `auth.user.displayname` - display name if available, otherwise `null`
* `auth.user.authenticator` - name of the method the user authenticated with
* `auth.user.groups` - array of groups the user is member of
* `auth.user.getAttribute("key")` - gets the `key` attribute of the user object, returns `null` if not set

## Displaying the current user and logout link
Displaying the current user and providing and option to log out is a basic functionality that should be added to your current theme.

```twig
{% if auth.user.authenticated %}
    <strong>{{ auth.user.id }}</strong>
    | <form method="POST" action="{{ "logout"|link }}" class="inline">
        {{ csrf_field("logout") }}
        <input type="submit" value="Logout" name="logout" class="link">
    </form>
{% else %}
    <a href="{{ "login"|link }}">Login</a>
{% endif %}
```

## Showing the display name if available
The display name is a friendly representation of the user's name, but depending on the method the user has authenticated it may not be always available.
```twig
{% if auth.user.displayname %}
    <strong>{{ auth.user.displayname }}</strong> ({{ auth.user.id }})
{% else %}
    <strong>{{ auth.user.id }}</strong>
{% endif %}
```

## Working with custom user attributes
The following example can be used to display user's profile picture:
```twig
{% if auth.user.getAttribute("img") %}
    <img class="profile" src="{{auth.user.getAttribute("img")}}">
{% endif %}
```

## Accessing plugin's configuration
It is good to display some parts only if they should be displayed - an example is the registration link, which depends on the plugin's configurtion.
```twig
{% if auth.plugin.getModule("localAuth").config.registration.enabled %}
    <a href="{{ "register"|link }}">Register</a>
{% endif %}
```

# Other examples
The complete example of PicoAuth integration into a template is available in [picoauth-theme](https://github.com/picoauth/picoauth-theme). You can install it using `composer require picoauth/picoauth-theme
`.