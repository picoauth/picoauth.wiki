Page locks are a very simple way of access restriction and are independent on user authentication. A locked page will present a single input asking for a key and only a person with a knowledge of the key can unlock it and access the page. The module providing page locking is called `PageLock` and its configuration is located in `config/PicoAuth/PageLock.yml`.

## Defining locks
Locks are defined separately from the pages they are applied to. A lock definition consists of its unique identifier and an unlock key.
```yaml
locks:
  secret:
    key: $2y$10$KMWh.9YkxhhNqoMRBmNU5OnlerVSIJbmIckenlW.Llsa8a9G8wd32
```

By default, keys are expected to be Bcrypt hashes. An `encoder` attribute can be specified to override this option. 

```yaml
  lock1:
    key: "secret_key"
    encoder: plain
```

A custom file can be set to be displayed on the lock screen. It can contain an explanation why the page is locked or how to obtain the key to unlock it.

```yaml
    file: locked_screen.md
```

## Applying named locks to pages
Locks are applied to pages in the `urls` key. URLs are matched in the same way as in the PageACL module. URL definitions are **case sensitive**. Option to set `recursive: false` is also available.

Example of usage:

```yaml
urls:
  /secret/locked:
    lock: secret
  /locked_A:
    lock: lock1
    recursive: false
```

## Closing the session
In order to provide an option to lock all unlocked pages (close page locks session), the following button can be added to the template. This will lock all pages, but will not log out the user. The standard logout can be used as well if the user is authenticated, otherwise the logout route is not accessible.
```twig
<form method="POST" action="{{ current_page.url }}">
  {{ csrf_field() }}
  <button type="submit" name="logout-locks">Close session</button>
</form>
```

This form can be displayed only when some locks are actually unlocked in the current session, that can be checked in Twig using the following statement `{% if auth.vars.locks is defined and auth.vars.locks is not empty %}...{% endif %}`. This method is used in the `picoauth-theme` example.