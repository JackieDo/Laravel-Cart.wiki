## Grouping of the carts
Imagine, one day, you need to build an online E-commerce Exchange platform with many stores. Each stall needs a separate shopping cart. So how do you group the shopping carts into a group, separate from the cart of recently viewed articles, to browse all the carts in the group when needed? This feature was born to solve that problem.

### Name of the groups
This issue will be easily solved with the `name($name)` method of the cart instance. Just pass the `$name` parameter with a group name in front of the shopping cart name, separated by a dot. Example:

```php
Cart::name('shopping.shop_1')->doSomething();
Cart::name('shopping.shop_2')->doSomething();
Cart::name('shopping.shop_3')->doSomething();

Cart::name('recently_viewed')->doSomething();
```

So you have 4 cart and the `shop_1`,` shop_2` and `shop_3` carts have been grouped into a group called `shopping`. Meanwhile cart `recently_viewed` does not belong to any group.

**Note:**

- You cannot use the `extra_info` keyword to set a name for the group.
- You can create a group with multi levels. Example: `shopping.shop.id_shop_1`, `shopping.shop.id_shop_2`... As such, you will have the `shop` group put under the` shopping` group.

### Check if the current cart has been grouped
Syntax:

```php
/**
 * Determines whether this cart has been grouped
 *
 * @return boolean
 */
Cart::hasBeenGrouped();
```

### Get the group name of any cart
Syntax:

```php
/**
 * Get the group name of the cart
 *
 * @return string
 */
Cart::getGroupName();
```

### Check if the cart belongs to a specific group
Syntax:

```php
/**
 * Determines whether this cart is in the specific group
 *
 * @param  string  $groupName The specific group name
 *
 * @return boolean
 */
Cart::isInGroup($groupName);
```

### Get details information of the group as Laravel Collection
Syntax:

```php
/**
 * Get all information of cart group as a collection
 *
 * @param  string  $groupName            The group part from cart name
 * @param  boolean $withCartsHaveNoItems Include carts have no items in the result
 * @param  boolean $withItems            Include details of added items in the result
 * @param  boolean $withActions          Include details of applied actions in the result
 * @param  boolean $withTaxes            Include details of applied taxes in the result
 *
 * @return Jackiedo\Cart\Details
 */
Cart::getGroupDetails($groupName = null, $withCartsHaveNoItems = false, $withItems = true, $withActions = true, $withTaxes = true);
```

### Set the extended information for the group
Syntax:

```php
/**
 * Set value for one or some extended informations of the group
 * using "dot" notation.
 *
 * @param  string       $groupName   The name of the cart group
 * @param  string|array $information The information want to set
 * @param  mixed        $value       The value of information
 *
 * @return $this
 */
Cart::setGroupExtraInfo($groupName, $information, $value = null);
```

### Get the extended information of the group
Syntax:

```php
/**
 * Get value of one or some extended informations of the group
 * using "dot" notation
 *
 * @param  string            $groupName   The name of the cart group
 * @param  null|string|array $information The information want to get
 * @param  mixed             $default     The return value if information does not exist
 *
 * @return mixed
 */
Cart::getGroupExtraInfo($groupName, $information = null, $default = null);
```

### Remove the extended information of the group
Syntax:

```php
/**
 * Remove one or some extended informations of the group
 * using "dot" notation
 *
 * @param  string            $groupName   The name of the cart group
 * @param  null|string|array $information The information want to remove
 *
 * @return $this
 */
Cart::removeGroupExtraInfo($groupName, $information = null);
```

## Working with Details Collection
You need to know that result of the `getDetails()` method is an instance of the `Jackiedo\Cart\Details` class and entended from Laravel Collection, so all methods you can call on a Laravel Collection are also available on it.

Example:

```php
$groupByTitle = Cart::name('shopping')->getDetails()->get('items')->groupBy('title');

return $groupByTitle;
```

**Note:**
- The values in this Collection are cloned from the real instance. Therefore, any direct changes to them do not change the information contained in the cart. To change the values ​​in the cart, you must use the methods provided.
- Each key in this Collection can accessed by the `get()` method, but with some enhancements to the `Details` class, you can more easily access entity attributes in a more succinct way.

Example:

```php
// Original way
$allItems   = $cartDetails->get('items');
$neededItem = $allItems->get('item_12324nsadsr96hjasdf7858');
$options    = $neededItem->get('options');
$size       = $options->get('size');

// Succinct way
$cartDetails->items->item_12324nsadsr96hjasdf7858->options->size;
```

Or with another example:

```php
// Original way
$groupByTitle = Cart::name('shopping')->getDetails()->get('items')->groupBy('title');

// Succinct way
$groupByTitle = Cart::name('shopping')->getDetails()->items->groupBy('title');
```
