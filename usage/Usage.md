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
$cart = Cart::newInstance($name = null);
```

Example:

```php
$cart1 = Cart::name('shopping');
$cart2 = Cart::newInstance('wishlist');
$cart3 = Cart::newInstance('wishlist');

// Get names
$name1 = $cart1->getName(); // shopping
$name2 = $cart2->getName(); // wishlist
$name3 = $cart3->getName(); // wishlist

// Compare the cart1 and cart2
// Will return False, because these two variables are separate objects
return $cart1 === $cart2 ? 'True' : 'False';

// Compare the cart2 and cart3
// Will return True, because these two variables are separate objects but have the same properties
return $cart2 === $cart3 ? 'True' : 'False';
```

**Tip:**
- Using the `name()` method is like having a person using two baskets in a supermarket.
- Using the `newInstance()` method is like having two people using two baskets or even using the same baskets in the supermarket.

### Use cart for commercial purposes or not
Whenever creating a cart, it can be used for commercial purposes or not. That depends on whether the cart name is listed in the `none_commercial_carts` setting in the configuration file (see [here](#none-commercial-carts)). Non-commercial carts are the carts have no information regarding money. This means that these carts only record the existence of the added items, the information of quantity, price ... will always be 0.

You can also set this status in your code with the following syntax:

```php
/**
 * Change whether the cart status is used for commercial or not.
 *
 * @param  boolean $status
 * @return Jackiedo\Cart\Cart
 */
Cart::useForCommercial($status = true);
```

Example:

```php
$shoppingCart = Cart::newInstance('shopping')->useForCommercial();
$shoppingCart->doSomething();

$recentlyViewed = Cart::newInstance('recently_viewed')->useForCommercial(false);
$recentlyViewed->doSomething();
```

**Note:**
- You can only set this status if the cart is empty, meaning that no items have been added, no taxes or actions have been applied.
- To check if a cart is commercially available, simply call the `isCommercialCart()` method.

### Add an item to cart
Adding an item to the cart is really simple, you just use the `addItem()` method, with the following syntax:

Syntax:

```php
/**
 * Add an item into the items container
 *
 * @param  array   $attributes The item attributes
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Item|null
 */
Cart::addItem(array $attributes = [], $withEvent = true)
```

Example:

```php
$shoppingCart   = Cart::name('shopping');
$recentlyViewed = Cart::newInstance('recently_viewed')->useForCommercial(false);

$productItem  = $shoppingCart->addItem([
    'id'       => 37,
    'title'    => 'Polo T-shirt for men',
    'quantity' => 2,
    'price'    => 100,
    ...
]);

$recentArticle  = $recentlyViewed->addItem([
    'id'    => 2,
    'title' => 'Demo artile on the blog',
]);
```

Available attributes of one item:
* (string|int) `id`: Raw id of the item, such as information from the id field in the database.
* (string) `title`: The name of the item.
* (int) `quantity`: Number of items to add to the cart.
* (float) `price`: The price of the item.
* (array) `options`: Optional item information, such as size, color...
* (boolean) `taxable`: Determines whether this item is taxable.
* (array) `extra_info`: Other extended information.
