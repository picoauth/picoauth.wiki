By default, PicoAuth renders forms (like login, registration, password change, etc.) using its own theme supplied with the plugin. This can be used, but for better and more fluent user experience it is good to integrate the authentication forms to your current theme. This can be done by placing the customized form templates to your theme directory. If a form theme is found in the current theme directory, it takes precedence over the default theme located in the plugin's directory.

To see what templates can be overridden, refer to the `PicoAuth/theme` directory.

## Overriding the base template
The simplest way is to customize only the base template, which is extended by all other PicoAuth templates. That way the structure of the forms will stay as default, but they will be placed into your custom template. PicoAuth base template is called `picoAuth_base.twig`. If providing a custom base template, make sure to include `{{ block("body") }}`, which is the place where the page content gets inserted to.

After the file `picoAuth_base.twig` is added to your template files, you will probably need to adjust your template's CSS to display the default forms properly.

## Overriding individual templates
If you need to edit the individual forms copy the form template you want to customize from `/plugins/PicoAuth/theme` to `/themes/your-theme` and edit the form as required. All forms contain a hidden CSRF field - make sure to keep this part intact when customizing the forms. Example of the field item for the login form:

```twig
{{ csrf_field("login") }}
```