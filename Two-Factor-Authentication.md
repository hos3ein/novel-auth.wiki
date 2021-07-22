
Add `TwoFactorAuthenticatable` to your eloquent model

```php
class User extends Authenticatable
{
    use TwoFactorAuthenticatable;
    ...
}
```

Then for more customization override Fortify `twoFactorQrCodeUrl()` method.


```php
public function twoFactorQrCodeUrl()
{
    return app(TwoFactorAuthenticationProvider::class)->qrCodeUrl(
        config('app.name'),
        $this->email ?? $this->phone,
        decrypt($this->two_factor_secret)
    );
}
```

## Routes

```php
Route::post('/otp-generator', function (Request $request){
    app(\Laravel\Fortify\Actions\EnableTwoFactorAuthentication::class)($request->user());
    return back();
});
Route::delete('/otp-generator', function (Request $request){
    app(\Laravel\Fortify\Actions\DisableTwoFactorAuthentication::class)($request->user());
    return back();
});
```