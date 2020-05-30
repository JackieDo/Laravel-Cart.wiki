You can install Laravel Cart through [Composer](https://getcomposer.org).

- First, at the root of your application directory, run the following command:

```
$ composer require jackiedo/cart:3.*
```

Since Laravel 5.5, [service providers and aliases are automatically registered](https://laravel.com/docs/5.5/packages#package-discovery). But if you are using Laravel 5.4 or earlier, you must perform these two steps:

- The second step is add the service provider. Open `config/app.php`, and add a new item to the `providers` section:

```
'Jackiedo\Cart\CartServiceProvider',
```

> **Note:** From Laravel 5.1, you should write as `Jackiedo\Cart\CartServiceProvider::class,`

- And the final step is add the following line to the `aliases` section in file `config/app.php`:

```
'Cart' => 'Jackiedo\Cart\Facades\Cart',
```

> **Note:** From Laravel 5.1, you should write as `'Cart' => Jackiedo\Cart\Facades\Cart::class,`
