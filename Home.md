## Install

```shell
composer require hos3ein/novel-auth
```

```shell
php artisan vendor:publish --provider="Hos3ein\NovelAuth\NovelAuthServiceProvider"
```

```shell
php artisan migrate
```

## The Novel Auth Service Provider

The `vendor:publish` command discussed above will also publish the `App\Providers\NovelAuthServiceProvider` class. You
should ensure this class is registered within the `providers` array of your application's `config/app.php` configuration
file.

```php
'providers' => [
    // ...
    App\Providers\NovelAuthServiceProvider::class
]
```

Add `HasOtpCodes` and `NovelAuthAuthenticatable` to your eloquent model

```php
class User extends Authenticatable
{
    use HasOtpCodes, NovelAuthAuthenticatable;
    ...
}
```

## Final step

Implement methods in `App\Actions\NovelAuth\OtpManager.php` in order to do how to send SMS or make a Call and others.

## License

Novel-Auth is open-sourced software licensed under the [MIT license](LICENSE.md).
