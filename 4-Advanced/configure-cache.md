PicoAuth configuration files are parsed and validated on each request. Usually this operation doesn't take a long time as the files are small. However, a configuration cache can be set up to speed up the processing.

## 1) Prepare the container.php for editing
Cache configuration requires changes in the plugin's dependency container. See the section about [Customizing the dependency container](4-Advanced/the-dependency-container).

## 2) Installing the cache implementation
PicoAuth can use any cache implementation adhering to the `Psr\SimpleCache\CacheInterface`. Project [php-cache](https://www.php-cache.com/) provides many implementations (like Apcu, Memcached, Redis). Select the implementation you want to use and require it using composer in your Pico installation.

Example:
```
composer require cache/apcu-adapter
```
## 3) Add the cache driver to the container.php
Open the `config/PicoAuth/container.php` and scroll down to the Cache configuration section. Insert the Fully-Qualified Class Name of the adapter under the `cache` key in the container definition.

```php
$pool = new \Cache\Adapter\Apcu();
$container->share('cache', $pool);
```
