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
// True, because these two variables are just an object.
return $shoppingCart === $wishlistCart ? 'True' : 'False';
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
// Will return True, because these two variables are separate objects
// but have the same properties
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
 * Add an item to the cart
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
    'options' => [
        'size' => [
            'label' => 'XL',
            'value' => 'XL'
        ],
        'color' => [
            'label' => 'Red',
            'value' => '#f00'
        ]
    ],
    'extra_info' => [
        'date_time' => [
            'added_at' => time(),
        ]
    ]
]);

$recentArticle  = $recentlyViewed->addItem([
    'id'    => 2,
    'title' => 'Demo artile on the blog',
]);
```

**The available input attributes of the addItem() method:**

You can pass the `addItem()` method an array of the following keys:

* `id`:
    - Description: Raw id of the item, such as information from the id field in the database.
    - Type: string | int
    - Required: true
    - Default: null
* `title`:
    - Description: The name of the item.
    - Type: string
    - Required: true
    - Default: null
* `quantity`:
    - Description: Number of items to add to the cart.
    - Type: int
    - Required: false
    - Default: 1
* `price`:
    - Description: The price of the item.
    - Type: float
    - Required: false
    - Default: 0
* `options`:
    - Description: Optional item information, such as size, color...
    - Type: array
    - Required: false
    - Default: []
* `taxable`:
    - Description: Specifies whether this item is taxable or not (will be explained later in advanced usage).
    - Type: boolean
    - Required: false
    - Default: true
* `extra_info`:
    - Description: Store other extended information.
    - Type: array
    - Required: false
    - Default: []

**The attributes of added item:**

Result of the `addItem()` method is an object. It contains the attributes that you passed into the `addItem()` method and has some other special attributes:

* `hash`:
    - Description: The unique identifier of item in the cart.
    - Type: string
* `total_price`:
    - Description: The total price of item, calculated by the product of `quantity` and price `attributes`.
    - Type: float
* `actions_count`:
    - Description: The number of applied actions for this item (will be explained later in advanced usage).
    - Type: int
* `actions_amount`:
    - Description: The amount of applied actions (will be explained later in advanced usage).
    - Type: float
* `subtotal`:
    - Description: The subtotal amount of item, calculated by the sum of `total_price` and `actions_amount` attrbutes.
    - Type: float
* `taxable_amount`:
    - Description: The amount will be taxable (will be explained later in advanced usage).
    - Type: float

The attributes of an added item can be accessed using the `get()` method with the following syntax:

```php
/**
 * Get value of attribute
 *
 * @param  string $attribute The attribute
 * @param  mixed  $default   The return value if attribute does not exist
 *
 * @return mixed
 */
Cart::get($attribute, $default = null);
```

Example:

```php
$cartItem = Cart::addItem([...]);

$hashCode  = $cartItem->get('hash');
$title     = $cartItem->get('title');
$quantity  = $cartItem->get('quantity');
$extraInfo = $cartItem->get('extra_info');
```

The attributes of an added item can also be accessed using a corresponding getter (called by the get prefix and attribute name in camel case) with the following syntax:

```php
/**
 * Get value of attribute
 *
 * @return mixed
 */
Cart::getAttributeNameInCamelCase();
```

Example:

```php
$cartItem = Cart::addItem([...]);

$hashCode  = $cartItem->getHash();
$title     = $cartItem->getTitle();
$quantity  = $cartItem->getQuantity();
$extraInfo = $cartItem->getExtraInfo();
```

**Some methods of added item:**

The added item has a few helpful methods:

* `getDetails($withActions = true)`:
    - Description: Retrieve all details information of added item as Laravel Collection.
    - Return: object (Jackiedo\Cart\Details extends Illuminate\Support\Collection)
* `getCart()`:
    - Description: Retrieve the cart that this item belongs to.
    - Return: object (Jackiedo\Cart\Cart)
* `getExtraInfo($information = null)`:
    - Description: Get value of one or some extended informations of this item using "dot" notation like as the Arr::get() helper of Laravel.
    - Return: mixed
    - Example: `$cartItem->getExtraInfo('date_time.added_at')`
* `getOptions($options = null)`:
    - Description: Get value of one or some options of this item using "dot" notation like as the Arr::get() helper of Laravel.
    - Return: mixed
    - Example: `$cartItem->getOptions('size.label')`
* `getOriginal($attribute = null)`:
    - Description: Get the original attribute value of this item.
    - Return: mixed
    - Example: `$cartItem->getOriginal('price')`

**Note:** The `hash` attribute is used to identify the different items in the cart. This information is made up of the id, price, and options attributes. This means that you can add the same item with same id, but with different prices or options attributes.

Example:

```php
$cart = Cart::name('shopping');

// If customer buys a product with quantity of 10 pieces
$item1 = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example product 1',
    'quantity' => 10,
    'price'    => 100,
    'options'  => [
        'size' => 'XL',
    ]
]);

// Then we bonus one more with a different size
$item2 = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example title 1',
    'quantity' => 1,
    'price'    => 0,
    'options'  => [
        'size' => 'M'
    ],
    'extra_info' => [
        'description' => 'This is a gift'
    ]
]);

// Compare item hash
// Will return False, because they have different prices and options
return $item1->getHash() === $item2->getHash() ? 'True' : 'False'
```

### Update the specific cart item
Syntax:

```php
/**
 * Update an item in the cart
 *
 * @param  string    $itemHash   The unique identifier of the item
 * @param  int|array $attributes New quantity of item or array of new attributes to update
 * @param  boolean   $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Item|null
 */
Cart::updateItem($itemHash, $attributes = [], $withEvent = true);
```

Example:

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    ...
]);

$updatedItem = $cart->updateItem($item->getHash(), [
    'title'      => 'New title',
    'extra_info' => [
        'date_time.updated_at' => time()
    ]
]);
```

**Note:**
- You can only update the `title`, `quantity`, `price`, `taxable`, `options` and `extra_info` attributes. Whenever you update cart item's info, the hash of cart item can be changed.
- If you update one of the `price` and `options` attributes, the `hash` attribute will change.

### Check for the existence of an item in the cart
Syntax:

```php
/**
 * Determines if the item exists in the cart
 *
 * @param  string $itemHash The unique identifier of the item
 *
 * @return boolean
 */
Cart::hasItem($itemHash);
```

### Get the specified cart item
Syntax:

```php
/**
 * Retrieve an item in the cart
 *
 * @param  string $itemHash The unique identifier of the item
 *
 * @return Jackiedo\Cart\Item
 */
Cart::getItem($itemHash);
```

### Get some specific cart items
#### Get all items in the cart
Syntax:

```php
/**
 * Get items in the cart using a set of hashes
 *
 * @return array
 */
Cart::getItems();
```

Example:

```php
// Get all items
$items = Cart::name('shopping')->getItems();

// Loop over all items and get item options
foreach ($items as $hash => $item) {
    print_r('<pre>');
    var_dump($item->getOptions());
    print_r('</pre>');
}
```

#### Get some items using a set of hashes
Syntax:

```php
/**
 * Get items in the cart using a set of hashes
 *
 * @param  array $aSetOfHashes The hash codes of the items need to get
 *
 * @return array
 */
Cart::getItems(array $aSetOfHashes);
```

Example:

```php
$matchedItems = Cart::name('shopping')->getItems([
    'item_f463238b660cac7006f7d775350e8360',
    'item_sf7897jkhdwGbsfg67456cfgc7006f7d'
]);
```

#### Get some items using a filter
Syntax:

```php
/**
 * Get items in the cart using a set of hashes
 *
 * @param  mixed   $filter    A closure or an array with item's attributes
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return array
 */
Cart::getItems($filter, $complyAll = true);
```

**Note:** The `$complyAll` parameter used to indicates that the results returned must satisfy all the conditions of the filter at the same time or that only parts of the filter.

Example:

```php
// Get all cart items that have color is red
$items = Cart::name('shopping')->getItems([
    'options' => [
        'color' => 'red'
    ]
]);

// Get all cart items that have title is [Polo T-shirt for men] AND size is [L]
$items = Cart::name('shopping')->getItems([
    'title'   => 'Polo T-shirt for men',
    'options' => [
        'size' => 'L'
    ]
]);

// Get all cart items that have id is [10], OR size is [M]
$items = Cart::name('shopping')->getItems([
    'id'      => 10,
    'options' => [
        'size' => 'M'
    ]
], false);

// Get all cart items that have the quantity attribute greater than or equal to 10
$items = Cart::name('shopping')->getItems(function($item) {
    return $item->getQuantity() >= 10;
});
```

### Remove the specific cart item
Syntax:

```php
/**
 * Remove an item from the cart
 *
 * @param  string  $itemHash  The unique identifier of the item
 * @param  boolean $withEvent Enable firing the event
 *
 * @return Jackiedo\Cart\Cart
 */
Cart::removeItem($itemHash, $withEvent = true);
```

### Remove all cart items
Syntax:

```php
/**
 * Delete all items in the items container
 *
 * @param  boolean $withEvent Enable firing the event
 *
 * @return Jackiedo\Cart\Cart
 */
Cart::clearItems($withEvent = true);
```

### Count the number of items in the cart
Syntax:

```php
/**
 * Count the number of items in the cart that match the given filter
 *
 * @param  mixed   $filter    Search filter
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return integer
 */
Cart::countItems($filter = null, $complyAll = true);
```

**Note:** The `$filter` and `$complyAll` parameters are used in the same way as the `getItems()` method.

### Sum the quantities of items in the cart
Syntax:

```php
/**
 * Sum the quantities of all items in the cart that match the given filter
 *
 * @param  mixed   $filter    Search filter
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return integer
 */
Cart::sumItemsQuantity($filter = null, $complyAll = true);
```

**Note:** The `$filter` and `$complyAll` parameters are used in the same way as the `getItems()` method.

### Get the total amount of the cart
Syntax:

```php
/**
 * Get the total amount of the current cart.
 *
 * @return float
 */
Cart::getTotal();
```

### Get details information of cart as a Laravel Collection
Syntax:

```php
/**
 * Get all information of cart as a collection
 *
 * @return Jackiedo\Cart\Details
 */
Cart::getDetails();
```
