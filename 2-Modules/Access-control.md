The module providing authorization via access control rules is called `PageACL` and its configuration is located in `config/PicoAuth/PageACL.yml`.

## Defining access rules
The access rules are defined under the `access` key. They are applied per page URL in Pico. URL definitions are **case sensitive**. Available options for rule definitions are:
* `users` - an array of user names which can access the page.
* `groups` - an array of groups with access to the page. A user having at least on group from the list will be granted access to view the page. Every authenticated user is member of the `default` group.
* `recursive` - By default, all rules are matched recursively to all sub-pages, while preferring the most specific one to the evaluated URL (for example having rules for `/a` and `/a/b`, page `/a/b/c` will be matched with rule `/a/b` and rule `/a` will not be considered). This can be disabled by setting `recursive: false` for the specific rule - that way a rule won't apply to any other sub-page, but only on the exact match.

An example of `config/PicoAuth/PageACL.yml`:

```yaml
access:
  /secret:
    groups: [default]     # Any authenticated user
  /secret/group:
    groups: [group]       # Any member of the "group"
  /secret/test:
    users: [test,user]    # Only the user "test" or "user"
  /:                      # This rule applies to the whole Pico site
    groups: [default]
```