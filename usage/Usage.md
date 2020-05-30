## Configuration
To be able to set the settings for this package, you need to publish the configuration file with the following command:

```
$ php artisan vendor:publish --provider="Jackiedo\Cart\CartServiceProvider" --tag="config"
```

This will create a `config/cart.php` file in root folder of your application. Through it, you can set the settings. Also, make sure you check for changes to the original config file in this package between releases. Currently there are the following settings:

#### Default cart name
The `default_cart_name` setting allows you to set the default name of the cart in case you do not specify a specific name.

#### None commercial carts
By default, the carts created will be used for commercial purposes, ie will contain money-related information.

The `none_commercial_carts` setting allows you to specify which carts (by the name) are not for commercial use but used for other purposes such as storing recent viewed items, compared items... They are have no information regarding money.

#### Use built-in tax system
The `use_builtin_tax` setting allows you to set the default state of using the built-in tax system or not every time you create a new cart.

#### Default tax rate
The `default_tax_rate` setting is the default tax rate used for each tax of the cart if you do not set the rate attribute every time apply a tax into cart.

#### Default rules of actions
The `default_action_rules` is the default rules attribute of action when you apply an action into cart or item. The value of this setting shows how to calculate the amount for the action.

The available keys and values ​​of this setting are:

| Key                  | Accepted values                                                               |
| -------------------- | ----------------------------------------------------------------------------- |
| enable               | true / false                                                                  |
| taxable              | true / false                                                                  |
| allow_others_disable | true / false                                                                  |
| disable_others       | null / 'previous_actions' / 'same_group_previous_actions' / 'previous_groups' |
| include_calculations | null / 'previous_actions' / 'same_group_previous_actions' / 'previous_groups' |
| max_amount           | null / a float number                                                         |
| min_amount           | null / a float number                                                         |

These values ​​will be explained in more detail below

#### Action groups order
The `action_groups_order` setting allows to prioritize groups of actions in ascending order. If not set, actions will be sorted according to the time of applied. In contrast, the actions will be sorted by groups order first, then sorted by the time of applied.

## Basic usage
### The Cart facade
Laravel Cart has a facade with name is `Jackiedo\Cart\Facades\Cart`. You can do any cart operation through this facade:

Example:

```php
<?php namespace YourNamespace;

use Jackiedo\Cart\Facades\Cart;

class YourClass
{
...
    $variable = Cart::doSomething();
...
}
```

### Dependency injection
Sine version 2.x of this package, it's possibly to use dependency injection to inject an instance of the Cart class into your controller or other class. In version 3.x, this feature is the same.

Example:

```php
<?php namespace App\Http\Controllers;

use App\Http\Controllers\Controller;
use App\Http\Requests;
use App\Product;
use Illuminate\Http\Request;
use Jackiedo\Cart\Cart;

class TestCartController extends Controller {

    protected $cart;

    public function __construct(Cart $cart)
    {
        $this->cart = $cart;
    }

    public function content()
    {
        $cartItems = $this->cart->name('shopping')->getItems();
    }

    public function addItem()
    {
        ...
        $cartItem = $this->cart->name('shopping')->addItem([
            ...
        ]);
    }
}

```

### Name of the carts
#### Identify cart to work by name
Laravel Cart supports working with multiple carts. This is useful for using different carts for different management purposes, such as shopping cart, recently viewed, compared items... So, to be able to distinguish between the shopping carts, use the following syntax to specify the cart you need to work with:

Syntax:

```php
    /**
     * Select a cart to work with
     *
     * @param  string|null $name The cart name
     *
     * @return Jackiedo\Cart\Cart
     */
    $cart = Cart::name($name);
```

Example:

```php
// Select the cart with named is `shopping` to work.
$cart = Cart::name('shopping');

// Perform a something with this instance
$cart->doSomething();

// Switch to `wishlist` cart and do something
Cart::name('wishlist')->doSomething();

// Do another thing also with `wishlist` cart
Cart::doAnother();

// Switch to `recently_viewed` cart and do something
Cart::name('recently_viewed')->doSomething();

// Go back to work with `shopping` cart
Cart::name('shopping')->doSomething();
...
```

**Note:**
- There is always a default cart name set in the configuration file (see [here](#default-cart-name)), so the first line of code you call to this package, that cart will be the cart with the name you have set up in the configuration file.
- Always keep in mind that the current active cart is the cart with the name you last specified.

#### Get the name of current cart
Whenever you need to know the name of the current cart, you use the following syntax:

Syntax:

```php
    /**
     * Get the current cart name
     *
     * @return string
     */
    $name = Cart::getName();
```

Example:

```php
// Select the cart with named is `shopping` to do something.
Cart::name('shopping')->doSomething();

// Switch to `wishlist` cart and do something
Cart::name('wishlist')->doSomething();

// get current cart name
$currentCartName = Cart::getName(); // wishlist
...
```

### The cart instances
You already know how to use the `name()` method to specify cart to work with. But keep in mind, it's just switching between carts with a single cart instance. Example:

```php
// Select the cart with named is `shopping` and assign to the variable.
$shoppingCart = Cart::name('shopping');

// Select the cart with named is `wishlist` and assign to the variable.
$wishlistCart = Cart::name('wishlist');

// Get name of shopping cart
$name = $shoppingCart->getName(); // wishlist

// Compare carts
return $shoppingCart === $wishlistCart ? 'True' : 'False'; // True, because these two variables are just an object.
```

Therefore, if you want to work with different shopping carts through separate instances, use the following syntax:

```php
    /**
     * Create an another cart instance with the specific name
     *
     * @param  string|null $name The cart name
     *
     * @return Jackiedo\Cart\Cart
     */
    $cart = Cart::newInstance($name);
```

Example:

```php
// Select the cart with named is `shopping` and assign to the variable.
$shoppingCart = Cart::name('shopping');

// Create new cart instance and use the cart with named is `wishlist`.
$wishlistCart = Cart::newInstance('wishlist');

// Get names
$name1 = $shoppingCart->getName(); // shopping
$name2 = $wishlistCart->getName(); // wishlist

// Compare carts
return $shoppingCart === $wishlistCart ? 'True' : 'False'; // False, because these two variables are separate objects
```
