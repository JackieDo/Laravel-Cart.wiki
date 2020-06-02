## The Cart facade
Laravel Cart has a facade with name is `Jackiedo\Cart\Facades\Cart`. You can do any cart operation through this facade:

**Example:**

```php
<?php namespace YourNamespace;

use Jackiedo\Cart\Facades\Cart;

class YourClass
{
    // ...
    public function yourMethod()
    {
        // ...
        $variable = Cart::doSomething();
    }
    // ...
}
```

## Using dependency injection
Sine version 2.x of this package, it's possibly to use dependency injection to inject an instance of the Cart class into your controller or other class. In version 3.x, this feature is the same.

**Example:**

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
        // ...
        $cartItem = $this->cart->name('shopping')->addItem([
            // ...
        ]);
    }
}

```

## Name of the carts
### Identify cart to work by name
Laravel Cart supports working with multiple carts. This is useful for using different carts for different management purposes, such as shopping cart, recently viewed, compared items... So, to be able to distinguish between the shopping carts, use the following syntax to specify the cart you need to work with:

**Method syntax:**

```php
/**
 * Select a cart to work with
 *
 * @param  string|null $name The cart name
 *
 * @return Jackiedo\Cart\Cart
 */
public function name($name);
```

**Example:**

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
```

**Note:**
- There is always a default cart name set in the configuration file (see [here](https://github.com/JackieDo/Laravel-Cart/wiki/Install-and-Config#default-cart-name)), so the first line of code you call to this package, that cart will be the cart with the name you have set up in the configuration file.
- Always keep in mind that the current active cart is the cart with the name you last specified.

### Get the name of current cart
Whenever you need to know the name of the current cart, you use the following syntax:

**Method syntax:**

```php
/**
 * Get the current cart name
 *
 * @return string
 */
public function getName();
```

**Example:**

```php
// Select the cart with named is `shopping` to do something.
Cart::name('shopping')->doSomething();

// Switch to `wishlist` cart and do something
Cart::name('wishlist')->doSomething();

// get current cart name
$currentCartName = Cart::getName(); // wishlist
```

## The cart instances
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

**Example:**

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

## Use cart for commercial purposes or not
Whenever creating a cart, it can be used for commercial purposes or not. That depends on whether the cart name is listed in the `none_commercial_carts` setting in the configuration file (see [here](https://github.com/JackieDo/Laravel-Cart/wiki/Install-and-Config#none-commercial-carts)). Non-commercial carts are the carts have no information regarding money. This means that these carts only record the existence of the added items, the information of quantity, price... will always be 0.

You can also set this status in your code with the following syntax:

```php
/**
 * Change whether the cart status is used for commercial or not.
 *
 * @param  boolean $status
 * @return Jackiedo\Cart\Cart
 */
public function useForCommercial($status = true);
```

**Example:**

```php
$shoppingCart = Cart::newInstance('shopping')->useForCommercial();
$shoppingCart->doSomething();

$recentlyViewed = Cart::newInstance('recently_viewed')->useForCommercial(false);
$recentlyViewed->doSomething();
```

**Note:**
- You can only set this status if the cart is empty, meaning that no items have been added, no taxes or actions have been applied.
- To check if a cart is commercially available, simply call the `isCommercialCart()` method.

## Add an item to cart
Adding an item to the cart is really simple, you just use the `addItem()` method, with the following syntax:

**Method syntax:**

```php
/**
 * Add an item to the cart
 *
 * @param  array   $attributes The item attributes
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Item|null
 */
public function addItem(array $attributes = [], $withEvent = true)
```

**Example:**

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

### The available input attributes of the addItem() method
You can pass the `addItem()` method an array of the following keys:

* **`id`**:
    - Description: Raw id of the item, such as information from the id field in the database.
    - Type: string | int
    - Required: true
    - Default: null
* **`title`**:
    - Description: The name of the item.
    - Type: string
    - Required: true
    - Default: null
* **`quantity`**:
    - Description: Number of items to add to the cart.
    - Type: int
    - Required: false
    - Default: 1
* **`price`**:
    - Description: The price of the item.
    - Type: float
    - Required: false
    - Default: 0
* **`options`**:
    - Description: Optional item information, such as size, color...
    - Type: array
    - Required: false
    - Default: []
* **`taxable`**:
    - Description: Specifies whether this item is taxable or not (will be explained later in advanced usage).
    - Type: boolean
    - Required: false
    - Default: true
* **`extra_info`**:
    - Description: Store other extended information.
    - Type: array
    - Required: false
    - Default: []

### The attributes of added item
Result of the `addItem()` method is an object. It contains the attributes that you passed into the `addItem()` method and has some other special attributes:

* **`hash`**:
    - Description: The unique identifier of item in the cart.
    - Type: string
* **`associated_class`**:
    - Description: The class name of associated model (will be explained later in advanced usage).
    - Type: string
* **`total_price`**:
    - Description: The total price of item, calculated by the product of `quantity` and price `attributes`.
    - Type: float
* **`actions_count`**:
    - Description: The number of applied actions for this item (will be explained later in advanced usage).
    - Type: int
* **`actions_amount`**:
    - Description: The amount of applied actions (will be explained later in advanced usage).
    - Type: float
* **`subtotal`**:
    - Description: The subtotal amount of item, calculated by the sum of `total_price` and `actions_amount` attrbutes.
    - Type: float
* **`taxable_amount`**:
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
public function get($attribute, $default = null);
```

**Example:**

```php
$cartItem = Cart::addItem([...]);

$hashCode  = $cartItem->get('hash');
$title     = $cartItem->get('title');
$quantity  = $cartItem->get('quantity');
$extraInfo = $cartItem->get('extra_info');
```

The attributes of an added item can also be accessed using a corresponding getter (called by the get prefix and attribute name in camel case) with the following syntax:

```php
getAttributeNameInCamelCase();
```

**Example:**

```php
$cartItem = Cart::addItem([...]);

$hashCode  = $cartItem->getHash();
$title     = $cartItem->getTitle();
$quantity  = $cartItem->getQuantity();
$extraInfo = $cartItem->getExtraInfo();
```

**Note:** The `hash` attribute is used to identify the different items in the cart. This information is made up of the `id`, `price`, and `options` attributes. This means that you can add the same item with same `id`, but with different `prices` or `options` attributes.

### Some methods of added item
The added item has a few helpful methods:

* **`getDetails($withActions = true)`**:
    - Description: Retrieve all details information of added item as Laravel Collection.
    - Return: object (`Jackiedo\Cart\Details`)
* **`getCart()`**:
    - Description: Retrieve the cart that this item belongs to.
    - Return: object (`Jackiedo\Cart\Cart`)
* **`getExtraInfo($information = null)`**:
    - Description: Get value of one or some extended informations of this item using "dot" notation like as the Arr::get() helper of Laravel.
    - Return: mixed
    - Example: `$cartItem->getExtraInfo('date_time.added_at')`
* **`getOptions($options = null)`**:
    - Description: Get value of one or some options of this item using "dot" notation like as the Arr::get() helper of Laravel.
    - Return: mixed
    - Example: `$cartItem->getOptions('size.label')`
* **`getOriginal($attribute = null)`**:
    - Description: Get the original attribute value of this item.
    - Return: mixed
    - Example: `$cartItem->getOriginal('price')`
* **`isTaxable()`**:
    - Description: Alias of the `getTaxable()` method
    - Return: boolean

### Get details information of the item
**Method syntax:**

```php
/**
 * Get details of the item as a collection
 *
 * @param  boolean $withActions Include details of applied actions in the result
 *
 * @return Jackiedo\Cart\Details
 */
public function getDetails($withActions = true);
```

The above method allows you to have a complete overview of all information of the added item. The result of this method is a Laravel Collection. All attributes of the item will be copied into the keys of this Collection. It is really useful for sending asynchronous data (such as working with ajax...), because you can easily convert it into a JSON format.

However, the number of keys in this Collection is not the same for every item, it depends on whether this item belongs to a commercial cart or not. By default, this Collection always has the `hash`, `associated_class`, `id`, `title`, `extra_info` keys. And if this item belongs to is a commercial cart, this Collection will has additional keys `quantity`, `price`, `taxable`, `total_price`, `actions_count`, `actions_amount`, `subtotal`, `options`, `applied_actions` as well as as the item's attributes.

## Update the specific cart item
**Method syntax:**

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
public function updateItem($itemHash, $attributes = [], $withEvent = true);
```

**Example:**

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    // ...
]);

$updatedItem = $cart->updateItem($item->getHash(), [
    'title'      => 'New title',
    'extra_info' => [
        'date_time.updated_at' => time()
    ]
]);
```

**Note:**
- You can only update the `title`, `quantity`, `price`, `taxable`, `options` and `extra_info` attributes.
- If you update one of the `price` and `options` attributes, the `hash` attribute will be changed.

## Check for the existence of an item in the cart
**Method syntax:**

```php
/**
 * Determines if the item exists in the cart
 *
 * @param  string $itemHash The unique identifier of the item
 *
 * @return boolean
 */
public function hasItem($itemHash);
```

## Get the specific cart item
**Method syntax:**

```php
/**
 * Retrieve an item in the cart
 *
 * @param  string $itemHash The unique identifier of the item
 *
 * @return Jackiedo\Cart\Item
 */
public function getItem($itemHash);
```

## Get some specific cart items
### Get all items in the cart
**Method syntax:**

```php
/**
 * Get items in the cart using a set of hashes
 *
 * @return array
 */
public function getItems();
```

**Example:**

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

### Get some items using a set of hashes
**Method syntax:**

```php
/**
 * Get items in the cart using a set of hashes
 *
 * @param  array $aSetOfHashes The hash codes of the items need to get
 *
 * @return array
 */
public function getItems(array $aSetOfHashes);
```

**Example:**

```php
$matchedItems = Cart::name('shopping')->getItems([
    'item_f463238b660cac7006f7d775350e8360',
    'item_sf7897jkhdwGbsfg67456cfgc7006f7d'
]);
```

### Get some items using a filter
**Method syntax:**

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
public function getItems($filter, $complyAll = true);
```

**Note:** The `$complyAll` parameter used to indicates that the results returned must satisfy all the conditions of the filter at the same time or that only parts of the filter.

**Example:**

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

## Remove the specific cart item
**Method syntax:**

```php
/**
 * Remove an item from the cart
 *
 * @param  string  $itemHash  The unique identifier of the item
 * @param  boolean $withEvent Enable firing the event
 *
 * @return Jackiedo\Cart\Cart
 */
public function removeItem($itemHash, $withEvent = true);
```

## Remove all cart items
**Method syntax:**

```php
/**
 * Delete all items in the items container
 *
 * @param  boolean $withEvent Enable firing the event
 *
 * @return Jackiedo\Cart\Cart
 */
public function clearItems($withEvent = true);
```

## Count the number of items in the cart
**Method syntax:**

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
public function countItems($filter = null, $complyAll = true);
```

**Note:** The `$filter` and `$complyAll` parameters are used in the same way as the `getItems()` method.

## Sum the quantities of items in the cart
**Method syntax:**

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
public function sumItemsQuantity($filter = null, $complyAll = true);
```

**Note:** The `$filter` and `$complyAll` parameters are used in the same way as the `getItems()` method.

## Get the total amount of the cart
**Method syntax:**

```php
/**
 * Get the total amount of the current cart.
 *
 * @return float
 */
public function getTotal();
```

## Get details information of the cart
**Method syntax:**

```php
/**
 * Get all information of cart as a collection
 *
 * @param  boolean $withItems   Include details of added items in the result
 * @param  boolean $withActions Include details of applied actions in the result
 * @param  boolean $withTaxes   Include details of applied taxes in the result
 *
 * @return Jackiedo\Cart\Details
 */
public function getDetails($withItems = true, $withActions = true, $withTaxes = true);
```

Like the item's `getDetails()` method, the above method allows you to have a complete overview of the information of the cart. This method returns a Laravel Collection, it is really useful for sending asynchronous data (such as working with ajax...), because you can easily convert it into a JSON format.

In addition, when you return the result of this method in the Laravel Controller, it is also automatically converted into JSON. Therefore, if your browser has a built-in extension for JSON parsing, you can quickly capture the details of the cart.

**Example:**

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
        $this->cart = $cart->name('shopping');
    }

    public function addItemUsingAjax($productId)
    {
        // ...
        $cartItem = $this->cart->addItem([
            // ...
        ]);
        // ...

        return $this->cart->getDetails()->toJson();
    }
}

```

**Note:**
- This Collection always has the following keys:
    + **`type`**:
        * Description: The type of this collection
        * Type: string
    + **`name`**:
        * Description: The name of the cart
        * Type: string
    + **`commercial_cart`**:
        * Description: Indicates whether this cart is a commercial cart
        * Type: boolean
    + **`enabled_builtin_tax`**:
        * Description: Indicates whether this cart use built-in tax system
        * Type: boolean
    + **`items_count`**:
        * Description: The number of added items in the cart
        * Type: int
    + **`quantities_sum`**:
        * Desciption: The sum quantities of all added items
        * Type: int
    + **`items`**:
        * Description: All added items
        * Type: array
    + **`extra_info`**:
        * Description: The extended information of the cart
        * Type: array
- If the built-in tax system of the cart is enabled, this Collection will has more another keys:
    + **`subtotal`**:
        * Description: The subtotal amount of the cart, calculated by the sum of `items_subtotal` and `actions_amount` keys
        * Type: float
    + **`taxes_count`**:
        * Description: The number of applied taxes to the cart
        * Type: int
    + **`taxable_amount`**:
        * Description: The amount will be taxable of the cart
        * Type: float
    + **`tax_rate`**:
        * Description: The sum tax rates of all applied taxes
        * Type: float
    + **`tax_amount`**:
        * Description: The tax amount of the cart, calculated based on `tax_rate` and `taxable_amount` keys
        * Type: float
    + **`applied_taxes`**:
        * Description: All apllied taxes
        * Type: array
- If the cart is a commercial cart, this Collection will has the following keys as well:
    + **`items_subtotal`**:
        * Description: The sum subtotals of all added items in the cart
        * Type: float
    + **`actions_count`**:
        * Description: The number of applied actions to the cart
        * Type: int
    + **`action_amount`**:
        * Description: The calculated amount of applied actions
        * Type: float
    + **`total`**:
        * Description: The final total amount of the cart, calculated as the sum of all amounts
        * Type: float
    + **`applied_actions`**:
        * Description: All applied actions to the cart
        * Type: array

## Set the extended information for the cart
**Method syntax:**

```php
/**
 * Set value for one or some extended informations of the cart
 * using "dot" notation
 *
 * @param  string|array $information The information want to set
 * @param  mixed        $value       The value of information
 *
 * @return $this
 */
public function setExtraInfo($information, $value = null);
```

This method works quite similar to Laravel's `Arr::set()` method. The thing is, it returns the current cart. So you can call it continuously. Example:

```php
$cart = Cart::name('shopping');

$cart->setExtraInfo('shipping.address', '123 ABCD Street, Dist DEF...')->setExtraInfo('shipping.receiver_name', 'Jackie Do');

// Or
$cart->setExtraInfo([
    'shipping.address'       => '123, Magna commodo fugiat eu consequat...',
    'shipping.receiver_name' => 'Jackie Do',
    'shipping.receive_hour'  => 1234567
]);

// Or
$cart->setExtraInfo([
    'shipping' => [
        'address'       => '123 ABCD Street, Dist DEF...',
        'receiver_name' => 'Jackie Do',
        'receive_hour'  => 1234567
    ]
]);
```

## Get the extended information of the cart
**Method syntax:**

```php
/**
 * Get value of one or some extended informations of the cart
 * using "dot" notation
 *
 * @param  null|string|array $information The information want to get
 * @param  mixed             $default     The return value if information does not exist
 *
 * @return mixed
 */
public function getExtraInfo($information = null, $default = null);
```

**Example:**

```php
$shippingAddress = $cart->getExtraInfo('shipping.address');

// Or get all information about shipping
$shippingInfo = $cart->getExtraInfo('shipping');

// Or get all extra information
$extraInfo = $cart->getExtraInfo();
```

## Remove the extended information of the cart
**Method syntax:**

```php
/**
 * Remove one or some extended informations of the cart
 * using "dot" notation
 *
 * @param  null|string|array $information The information want to remove
 *
 * @return $this
 */
public function removeExtraInfo($information = null);
```

**Example:**

```php
// Remove one specific information
$cart->removeExtraInfo('shipping.receiver_name');

// Or remove some specific information
$cart->removeExtraInfo([
    'information_1',
    'information_2',
]);

// Or remove all information
$cart->removeExtraInfo();
```

## Destroy the cart
**Method syntax:**

```php
/**
 * Remove cart from session
 *
 * @param  boolean $withEvent Enable firing the event
 *
 * @return boolean
 */
public function destroy($withEvent = true);
```

This method will remove the current cart from session include added items, applied taxes, applied actions, extended information and configurations of the cart.
