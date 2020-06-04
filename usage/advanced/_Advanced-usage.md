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
**Method syntax:**

```php
/**
 * Determines whether this cart has been grouped
 *
 * @return boolean
 */
public function hasBeenGrouped();
```

### Get the group name of any cart
**Method syntax:**

```php
/**
 * Get the group name of the cart
 *
 * @return string
 */
public function getGroupName();
```

### Check if the cart belongs to a specific group
**Method syntax:**

```php
/**
 * Determines whether this cart is in the specific group
 *
 * @param  string  $groupName The specific group name
 *
 * @return boolean
 */
public function isInGroup($groupName);
```

### Get details information of the group
**Method syntax:**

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
public function getGroupDetails($groupName = null, $withCartsHaveNoItems = false, $withItems = true, $withActions = true, $withTaxes = true);
```

### Set the extended information for the group
**Method syntax:**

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
public function setGroupExtraInfo($groupName, $information, $value = null);
```

**Note:** If the `$groupName` parameter is not passed, the details of the parent group of current cart will be returned.

### Get the extended information of the group
**Method syntax:**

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
public function getGroupExtraInfo($groupName, $information = null, $default = null);
```

### Remove the extended information of the group
**Method syntax:**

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
public function removeGroupExtraInfo($groupName, $information = null);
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

## Working with tax
Laravel Cart has a built-in taxing system that applies to the carts. You can decide whether to use this system or not.

### Enabled built-in taxing system
You can do this by setting the `use_builtin_tax` entry in the configuration file to true (see [here](https://github.com/JackieDo/Laravel-Cart/wiki/Install-and-Config#use-built-in-tax-system)).

You can also decide whether each cart uses this taxing system with the following syntax:

```php
/**
 * Enable or disable built-in tax system for the cart.
 * This is only possible if the cart is empty
 *
 * @param  boolean $status
 *
 * @return $this
 */
public function useBuiltinTax($status = true);
```

**Note:**
- You can only set this status if the cart is empty, meaning that no items have been added, no taxes or actions have been applied.
- To check if current cart is using this taxing system, simply call the `isEnabledBuiltinTax()` method.
- If the cart is non-commcercial cart, this taxing system will be disabled.

### Tax calculation method of the taxing system
The built-in tax system of Laravel Cart calculates the tax amount through 2 steps:

- Step 1: Calculates the taxable amount of all items in the cart (including taxable actions that apply to the item).
- Step 2: Calculates the taxable amount of applied actions to the cart.
- Step 3: Calculates the total taxable amount by sum the amounts in steps 1 and 2.
- Step 4: Calculates the tax amount based on the tax rate and the total taxable amount in step 3.

### Apply a tax
**Method syntax:**

```php
/**
 * Add a tax into the taxes container of this cart
 *
 * @param  array   $attributes The tax attributes
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Tax|null
 */
public function applyTax(array $attributes = [], $withEvent = true)
```

**Example:**

```php
$cart = Cart::name('shopping');

$tax = $cart->applyTax([
    'id'         => 123,
    'title'      => 'VAT 10%',
    'rate'       => 10,
    'extra_info' => [
        'description'    => 'The V.A.T tax',
        'reference_link' => 'https://example.com'
    ]
]);
```

**Note:** You can apply many different tax to your cart.

#### The available input attributes of the applyTax() method
You can pass the `applyTax()` method an array of the following keys:

* **`id`**:
    - Description: Raw id of the tax, such as information from the id field in the database.
    - Type: string | int
    - Required: true
    - Default: null
* **`title`**:
    - Description: The short title of the tax.
    - Type: string
    - Required: true
    - Default: null
* **`rate`**:
    - Description: The tax rate.
    - Type: float
    - Required: true
    - Default: The `default_tax_rate` setting in the configuration file (see [here](https://github.com/JackieDo/Laravel-Cart/wiki/Install-and-Config#default-tax-rate))
* **`extra_info`**:
    - Description: Store other extended information.
    - Type: array
    - Required: false
    - Default: []

#### The attributes of applied tax
Result of the `applyTax()` method is an object. It contains the attributes that you passed into the `applyTax()` method and has some other special attributes:

* **`hash`**:
    - Description: The unique identifier of tax in the cart.
    - Type: string
* **`amount`**:
    - Description: The clacualted tax amount for the cart.
    - Type: float

Just like added items, these tax attributes can also be accessed by the `get()` method or by the corresponding getter. See [here](https://github.com/JackieDo/Laravel-Cart/wiki/_Basic-usage#the-attributes-of-added-item).

#### Some methods of applied tax
The applied tax has a few helpful methods:

* **`getDetails($withActions = true)`**:
    - Description: Retrieve all details information of applied tax as Laravel Collection.
    - Return: object (`Jackiedo\Cart\Details`)
* **`getCart()`**:
    - Description: Retrieve the cart that this tax belongs to.
    - Return: object (`Jackiedo\Cart\Cart`)
* **`getExtraInfo($information = null)`**:
    - Description: Get value of one or some extended informations of this item using "dot" notation like as the Arr::get() helper of Laravel.
    - Return: mixed
    - Example: `$tax->getExtraInfo('description')`
* **`getOriginal($attribute = null)`**:
    - Description: Get the original attribute value of this item.
    - Return: mixed
    - Example: `$tax->getOriginal('rate')`

#### Get details information of the tax
**Method syntax:**

```php
/**
 * Get details of the applied tax as a collection
 *
 * @return Jackiedo\Cart\Details
 */
public function getDetails();
```

The result of this method always has the `hash`, `id`, `title`, `rate`, `amount` and `extra_info` keys.

### Check for the existence of a tax
**Method syntax:**

```php
/**
 * Determines if the tax exists in the cart
 *
 * @param  string $taxHash The unique identifier of the tax
 *
 * @return boolean
 */
public function hasTax($taxHash);
```

### Get the specific applied tax
**Method syntax:**

```php
/**
 * Get an applied tax in the cart
 *
 * @param  string $taxHash The unique identifire of the tax instance
 *
 * @return Jackiedo\Cart\Tax
 */
public function getTax($taxHash);
```

### Update the specific applied tax
**Method syntax:**

```php
/**
 * Update a tax in the taxes container
 *
 * @param  string  $taxHash    The unique identifire of the tax instance
 * @param  array   $attributes The new attributes
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Tax|null
 */
public function updateTax($taxHash, array $attributes = [], $withEvent = true);
```

**Note:** You can only update the `title`, `rate`, `extra_info` attributes.

### Get some specific applied taxes
**Method syntax:**

```php
/**
 * Get all tax of this cart that match the given filter
 *
 * @param  mixed   $filter    Search filter
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return array
 */
public function getTaxes($filter = null, $complyAll = true);
```

This method works relatively similar to the `getItems()` method. You can refer to [here](https://github.com/JackieDo/Laravel-Cart/wiki/_Basic-usage#get-some-specific-cart-items)

### Count the number of applied taxes
**Method syntax:**

```php
/**
 * Count all taxes in the cart that match the given filter
 *
 * @param  mixed   $filter    Search filter
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return integer
 */
public function countTaxes($filter = null, $complyAll = true);
```

### Remove the specific applied tax
**Method syntax:**

```php
/**
 * Remove an applied tax from the cart
 *
 * @param  string  $taxHash   The unique identifier of the tax instance
 * @param  boolean $withEvent Enable firing the event
 *
 * @return $this
 */
public function removeTax($taxHash, $withEvent = true);
```

### Remove all applied taxes
**Method syntax:**

```php
/**
 * Remove all apllied taxes from the cart
 *
 * @param  boolean $withEvent Enable firing the event
 *
 * @return $this
 */
public function clearTaxes($withEvent = true);
```

### Get total taxable amount
**Method syntax:**

```php
/**
 * Calculate total taxable amounts include the taxable amount of cart and all items
 *
 * @return float
 */
public function getTaxableAmount();
```

**Note:** Refer to the tax calculation method [here](#tax-calculation-method-of-the-taxing-system).

### Get total tax rate
**Method syntax:**

```php
/**
 * Get the total tax rate applied to the current cart.
 *
 * @return float
 */
public function getTaxRate();
```

### Get total tax amount
**Method syntax:**

```php
/**
 * Get the total tax amount applied to the current cart.
 *
 * @return float
 */
public function getTaxAmount();
```

**Note:** Refer to the tax calculation method [here](#tax-calculation-method-of-the-taxing-system).

## Working with actions
### What is action?
Actions help us to change the money amount of the cart such as discounts, taxes, shipping costs... Actions can be applied to items or carts.

**Note:** Actions can only be applied when the cart is a commercial cart.

### Apply an action
**Method syntax:**

```php
/**
 * Add an action into the actions container
 *
 * @param  array   $attributes The action attributes
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Action|null
 */
public function applyAction(array $attributes = [], $withEvent = true);
```

**Example:**

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    // ...
]);

$item->applyAction([
    'group'      => 'Discount',
    'id'         => 1,
    'title'      => 'Sale 10%',
    'value'      => '-10%',
    'extra_info' => [
        'description' => 'Winter sale program'
    ]
]);

$cart->applyAction([
    'group' => 'Additional costs',
    'id'    => 123,
    'title' => 'Shipping cost',
    'value' => 20
]);
```

**Note:**
- You can apply many different actions to an instance.
- Always pay attention to the order in which actions are applied to each instance because different orders may change the money amount ​​differently.

#### The available input attributes of the applyAction() method
You can pass the `applyAction()` method an array of the following keys:

* **`id`**:
    - Description: Raw id of the action, such as information from the id field in the database.
    - Type: string | int
    - Required: true
    - Default: null
* **`title`**:
    - Description: The name of the action.
    - Type: string
    - Required: true
    - Default: null
* **`group`**:
    - Description: Grouping for action.
    - Type: string
    - Required: false
    - Default: 'unknown'
* **`value`**:
    - Description: The changed value will be applied.
    - Type: float | string (percentage)
    - Required: false
    - Default: 0
* **`target`**:
    - Description: The target of the action.
    - Type: string
    - Required: false
    - Default: 'items\_subtotal' (for the cart) | 'total\_price' (for the item)
* **`rules`**:
    - Description: The handling rules for action.
    - Type: array
    - Required: false
    - Default: The `default_action_rules` setting in the configuration file (see [here](https://github.com/JackieDo/Laravel-Cart/wiki/Install-and-Config#default-rules-of-actions))
* **`extra_info`**:
    - Description: Store other extended information.
    - Type: array
    - Required: false
    - Default: []

#### The attributes of an applied action
Result of the `applyAction()` method is an object. It contains the attributes that you passed into the `applyAction()` method and has some other special attributes:

* **`hash`**:
    - Description: The unique identifier of action in the cart.
    - Type: string
* **`enabled`**:
    - Description: Activate state of the action.
    - Type: boolean
* **`taxable`**:
    - Description: Taxable state of action
    - Type: boolean
* **`amount`**:
    - Description: The clacualted amount for the action.
    - Type: float

Just like added items, these action attributes can also be accessed by the `get()` method or by the corresponding getter. See [here](https://github.com/JackieDo/Laravel-Cart/wiki/_Basic-usage#the-attributes-of-added-item).

#### Some methods of an applied action
The added item has a few helpful methods:

* **`getDetails()`**:
    - Description: Retrieve all details information of action as Laravel Collection.
    - Return: object (`Jackiedo\Cart\Details`)
* **`getCart()`**:
    - Description: Retrieve the cart that this action belongs to.
    - Return: object (`Jackiedo\Cart\Cart`)
* **`getParentNode()`**
    - Description: Get the parent node instance of this action. It will return current cart instance if action is applied to the cart or return item instance if this action is applied to the item.
    - Return: object (`Jackiedo\Cart\Cart` or `Jackiedo\Cart\Item`)
* **`getExtraInfo($information = null)`**:
    - Description: Get value of one or some extended informations of this action using "dot" notation like as the Arr::get() helper of Laravel.
    - Return: mixed
    - Example: `$action->getExtraInfo('date_time.added_at')`
* **`getRules($rule = null, $default = null)`**:
    - Description: Get value of one rule of this action using "dot" notation like as the Arr::get() helper of Laravel.
    - Return: mixed
    - Example: `$action->getRules('min_amount')`
* **`getOriginal($attribute = null)`**:
    - Description: Get the original attribute value of this action.
    - Return: mixed
    - Example: `$action->getOriginal('value')`
* **`isEnabled()`**:
    - Description: Indicates whether this action is enabled
    - Return: boolean
* **`isTaxable()`**:
    - Description: Indicates whether this action is taxable
    - Return: boolean

#### Get details information of the action
**Method syntax:**

```php
/**
 * Get details of the action as a collection
 *
 * @return Jackiedo\Cart\Details
 */
public function getDetails();
```

**Example:**

```php
$action = $item->applyAction([
    // ...
]);

return $action->getDetails();
```

**Note:** The result of this method always has the `hash`, `group`, `id`, `title`, `target`, `value`, `rules`, `enabled`, `amount` and `extra_info` keys. And, if the cart that this action belongs to enabled built-in taxing system, the result will has the `taxable` key.

### Update the specific applied tax
**Method syntax:**

```php
/**
 * Update an action in the actions container
 *
 * @param  string  $actionHash The unique identifier of the action
 * @param  array   $attributes The new attributes
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Action|null
 */
public function updateAction($actionHash, array $attributes = [], $withEvent = true);
```

### Check for the existence of an action
**Method syntax:**

```php
/**
 * Determines if the action exists in the actions container by given action hash
 *
 * @param  string $actionHash The unique identifier of the action
 *
 * @return boolean
 */
public function hasAction($actionHash);
```

### Get the specific applied action
**Method syntax:**

```php
/**
 * Get an action in the actions container
 *
 * @param  string $actionHash The unique identifier of the action
 *
 * @return Jackiedo\Cart\Action
 */
public function getAction($actionHash);
```

**Note:** You can only update the `title`, `group`, `value`, `rules`, `extra_info` attributes.

### Get some specific applied actions
**Method syntax:**

```php
/**
 * Get all actions in the actions container that match the given filter
 *
 * @param  mixed   $filter    Search filter
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return array
 */
public function getActions($filter = null, $complyAll = true);
```

**Note:** This method works relatively similar to the `getItems()` method. You can refer to [here](https://github.com/JackieDo/Laravel-Cart/wiki/_Basic-usage#get-some-specific-cart-items).

### Count the number of applied actions
**Method syntax:**

```php
/**
 * Count all actions in the actions container that match the given filter
 *
 * @param  mixed   $filter    Search filter
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return integer
 */
public function countActions($filter = null, $complyAll = true);
```

### Remove the specific applied action
**Method syntax:**

```php
/**
 * Remove an action from the actions container
 *
 * @param  string  $actionHash The unique identifier of the action
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return $this
 */
public function removeAction($actionHash, $withEvent = true);
```

### Remove all applied actions
**Method syntax:**

```php
/**
 * Remove all actions from the actions container
 *
 * @param  boolean $withEvent Enable firing the event
 *
 * @return $this
 */
public function clearActions($withEvent = true);
```

### Sum amount of all applied actions
**Method syntax:**

```php
/**
 * Calculate the sum of action amounts in the actions container that match the given filter
 *
 * @param  mixed   $filter    Search filter
 * @param  boolean $complyAll Indicates that the results returned must satisfy
 *                            all the conditions of the filter at the same time
 *                            or that only parts of the filter.
 *
 * @return float
 */
public function sumActionsAmount($filter = null, $complyAll = true);
```

### Handling the calculation method of the action
To do this, you need to know that each action has three information affecting the calculation method. Which is the `target` attribute, the `rules` attribute and the order of applying. We will go find out each information.

#### The target attribute of action
This attribute specifies which amount of action will be calculated based on. Available values of this attribute are `items_subtotal`, `total_price` and `price`.

If the action is applied to the cart, this attribute will always be set to `items_subtotal`, you don't need to change it. But if the action is applied to the item, you have the choice to set the value of this attribute to `total_price` or` price`.

**Example 1 - Apply action to the cart - Value is float type:**

```php
$cart = Cart::name('shopping');

$item1 = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example title 1',
    'quantity' => 2,
    'price'    => 200
]);

$item2 = $cart->addItem([
    'id'       => 2,
    'title'    => 'Example title 2',
    'quantity' => 2,
    'price'    => 200
]);

$action = $cart->applyAction([
    'id'    => 1,
    'title' => 'Discount 10$',
    'value' => -10
]);

print_r($action->getAmount());      // -10

print_r($cart->getItemsSubtotal()); // 800
print_r($cart->sumActionsAmount()); // -10
print_r($cart->getSubtotal());      // 790
```

**Example 1 - Apply action to the cart - Value is percentage:**

```php
$cart = Cart::name('shopping');

$item1 = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example title 1',
    'quantity' => 2,
    'price'    => 200
]);

$item2 = $cart->addItem([
    'id'       => 2,
    'title'    => 'Example title 2',
    'quantity' => 2,
    'price'    => 200
]);

$action = $cart->applyAction([
    'id'    => 1,
    'title' => 'Discount 10%',
    'value' => '-10%'
]);

print_r($action->getAmount());      // -80

print_r($cart->getItemsSubtotal()); // 800
print_r($cart->sumActionsAmount()); // -80
print_r($cart->getSubtotal());      // 720
```

**Example 3 - Apply action to the item - Value is float type:**

```php
$cart = Cart::name('shopping');

$item1 = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example title 1',
    'quantity' => 2,
    'price'    => 200
]);

$action1 = $item1->applyAction([
    'id'     => 1,
    'title'  => 'Discount 10$',
    'value'  => -10,
    'target' => 'total_price'
]);

$item2 = $cart->addItem([
    'id'       => 2,
    'title'    => 'Example title 2',
    'quantity' => 2,
    'price'    => 200
]);

$action2 = $item2->applyAction([
    'id'     => 1,
    'title'  => 'Discount 10$',
    'value'  => -10,
    'target' => 'price'
]);

print_r($action1->getAmount());      // -10
print_r($item1->getTotalPrice());    // 400
print_r($item1->sumActionsAmount()); // -10
print($item1->getSubtotal());        // 390

print_r($action2->getAmount());      // -20
print_r($item2->getTotalPrice());    // 400
print_r($item2->sumActionsAmount()); // -20
print($item2->getSubtotal());        // 380

print_r($cart->getItemsSubtotal());  // 770
print_r($cart->sumActionsAmount());  // 0
print_r($cart->getSubtotal());       // 770
```

**Example 4 - Apply action to the item - Value is percentage:**

```php
$cart = Cart::name('shopping');

$item1 = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example title 1',
    'quantity' => 2,
    'price'    => 200
]);

$action1 = $item1->applyAction([
    'id'     => 1,
    'title'  => 'Discount 10%',
    'value'  => '-10%',
    'target' => 'total_price'
]);

$item2 = $cart->addItem([
    'id'       => 2,
    'title'    => 'Example title 2',
    'quantity' => 2,
    'price'    => 200
]);

$action2 = $item2->applyAction([
    'id'     => 1,
    'title'  => 'Discount 10%',
    'value'  => '-10%',
    'target' => 'price'
]);

print_r($action1->getAmount());      // -40
print_r($item1->getTotalPrice());    // 400
print_r($item1->sumActionsAmount()); // -40
print($item1->getSubtotal());        // 360

print_r($action2->getAmount());      // -40
print_r($item2->getTotalPrice());    // 400
print_r($item2->sumActionsAmount()); // -40
print($item2->getSubtotal());        // 360

print_r($cart->getItemsSubtotal());  // 720
print_r($cart->sumActionsAmount());  // 0
print_r($cart->getSubtotal());       // 720
```

#### The rules attribute of action
This attribute is set as an array of rules. Available rules are `enable`, `taxable`, `allow_others_disable`, `disable_others`, `include_calculations`, `max_amount`, `min_amount`.

The default value of the rules can be set in the configuration file or using the `setDefaultActionRules()` method of the cart instance with the syntax:

```php
/**
 * Set default action rules for the cart.
 * This is only possible if the cart is empty
 *
 * @param array $rules The default action rules
 */
public function setDefaultActionRules(array $rules = []);
```

**Note:** The above method is only available when the cart is empty (not adding items, not applying actions and taxes).

##### The `enable` rule
- Type: boolean
- Available values: true | false

This rule allows to enable or disable the current action. It is more useful than having to add or delete actions repeatedly, which will change the order of action. The amount of an action is only calculated when that action is enabled.

**Example:**

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example product',
    'quantity' => 2,
    'price'    => 200
]);

$action1 = $cart->applyAction([
    'id'    => 1,
    'title' => 'Discount 10%',
    'value' => '-10%',
    'rules' => [
        'enable' => false
    ]
]);

$action2 = $cart->applyAction([
    'id'    => 2,
    'title' => 'Discount 10% again',
    'value' => '-10%',
    'rules' => [
        'enable' => true
    ]
]);

print_r($action1->getAmount());     // 0
print_r($action2->getAmount());     // -40
print_r($cart->sumActionsAmount()); // -40
print_r($cart->getSubtotal());      // 360 (400 - 40)
```

**Note:**
- One action may disable another.
- One action may be disabled by another action.

##### The `allow_others_disable` rule
- Type: boolean
- Available values: true | false

If you set this rule to true, the activation status of the action may be changed by another action even though the `enable` rule is true. If you don't want this to happen, set the value to false.

##### The `disable_others` rule
- Type: null | string
- Available values: null | 'previous_actions' | 'same_group_previous_actions' | 'previous_groups'

This rule allows to disable one or several other actions when they are applied to the same instance. Depending on the value of the rule, we determine which actions will be disabled.

- `null`: Do not disable any rules.
- `previous_actions`: Disable pre-applied actions if they allow and irrespective of group.
- `same_group_previous_actions`: Disable pre-applied actions if they allow and in the same group as this one.
- `previous_groups`: Disable the actions that are in the group before this action group if they allow.

**Example:**

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example product',
    'quantity' => 2,
    'price'    => 200
]);

$action1 = $cart->applyAction([
    'group' => 'discount',
    'id'    => 1,
    'title' => 'Discount 10%',
    'value' => '-10%',
    'rules' => [
        'enable'               => true,
        'allow_others_disable' => true
    ]
]);

$action2 = $cart->applyAction([
    'group' => 'discount',
    'id'    => 2,
    'title' => 'Discount 10% again',
    'value' => '-10%',
    'rules' => [
        'enable'               => true,
        'allow_others_disable' => true
        'disable_others'       => 'previous_actions'
    ]
]);

$action3 = $cart->applyAction([
    'group' => 'additional_costs',
    'id'    => 3,
    'title' => 'Shipping cost 20$',
    'value' => 20,
    'rules' => [
        'enable'         => true,
        'disable_others' => 'same_group_previous_actions',
    ]
]);

// $action1 will be disabled by $action2
// because it is pre-applied $action2

// $action3 will not disable any action
// because $action1 and $action2 are not
// in same group with it

print_r($action1->getAmount());     // 0
print_r($action2->getAmount());     // -40
print_r($action3->getAmount());     // 20
print_r($cart->sumActionsAmount()); // -20 (- 40 + 20)
print_r($cart->getSubtotal());      // 380 (400 - 20)
```

##### The `include_calculations` rule
- Type: null | string
- Available values: null | 'previous_actions' | 'same_group_previous_actions' | 'previous_groups'

This rule allows to includes the calculation of one or more actions into the target before the calculation for this action. Depending on the value of the rule, we determine which calculation of the action will be included in the target.

- `null`: Always calculate based on the target.
- `previous_actions`: Calculate after adding the calculation of pre-applied actions to the target, irrespective of group.
- `same_group_previous_actions`: Calculate after adding the calculation of pre-applied actions to the target if they are in the same group as this one.
- `previous_groups`: Calculate after adding the calculation of actions in the group before this action group to the target.

**Example:**

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example product',
    'quantity' => 2,
    'price'    => 200
]);

$action1 = $cart->applyAction([
    'group' => 'discount',
    'id'    => 1,
    'title' => 'Discount 10%',
    'value' => '-10%',
    'rules' => [
        'enable'               => true,
        'disable_others'       => null,
        'include_calculations' => 'previous_actions'
    ]
]);

$action2 = $cart->applyAction([
    'group' => 'discount',
    'id'    => 2,
    'title' => 'Discount 10% again',
    'value' => '-10%',
    'rules' => [
        'enable'               => true,
        'disable_others'       => null,
        'include_calculations' => 'previous_actions'
    ]
]);

$action3 = $cart->applyAction([
    'group' => 'additional_costs',
    'id'    => 3,
    'title' => 'Service charge 10%',
    'value' => '10%',
    'rules' => [
        'enable'               => true,
        'disable_others'       => null,
        'include_calculations' => null
    ]
]);

print_r($action1->getAmount());     // -40 (-10% of 400)
print_r($action2->getAmount());     // -36 (-10% of 360)
print_r($action3->getAmount());     // 40 (10% of 400)
print_r($cart->sumActionsAmount()); // -36 (- 40 - 36 + 40)
print_r($cart->getSubtotal());      // 364 (400 - 36)
```

##### The `max_amount` and `min_amount` rule
- Type: null | float

This rule allows to determine the limit of the calculation. It only works when the `value` attribute of action is a percentage. Example:

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example product',
    'quantity' => 2,
    'price'    => 200
]);

$action = $cart->applyAction([
    'group' => 'discount',
    'id'    => 1,
    'title' => 'Discount 10%',
    'value' => '-10%',
    'rules' => [
        'max_amount' => -30 // Discount 10% but do not exceed -30
    ]
]);

print_r($action->getAmount());      // -30
print_r($cart->sumActionsAmount()); // -30
print_r($cart->getSubtotal());      // 370 (400 - 30)
```

##### The `taxable` rule
- Type: boolean
- Available values: true | false

This rule indicates whether the amount of the action is taxable. It only works if the built-in taxing system has been activated.

**Example:**

```php
$cart = Cart::name('shopping');
$item = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example product',
    'quantity' => 2,
    'price'    => 200,
    'taxable'  => true
]);

$action1 = $cart->applyAction([
    'group' => 'discount',
    'id'    => 1,
    'title' => 'Discount 10%',
    'value' => '-10%',
]);

$action2 = $cart->applyAction([
    'group' => 'additional_costs',
    'id'    => 1,
    'title' => 'Shipping costs',
    'value' => '20',
    'rules'  => [
        'taxable' => false // Not taxable
    ]
]);

$tax = $cart->applyTax([
    'id'    => 1,
    'title' => 'VAT 10%',
    'rate'  => 10
]);

print_r($action1->getAmount());     // -40
print_r($action2->getAmount());     // 20
print_r($cart->sumActionsAmount()); // -20
print_r($cart->getSubtotal());      // 380 (400 - 20)
print_r($cart->getTaxableAmount()); // 360 (400 - 40)
print_r($cart->getTaxAmount());     // 36 (360 * 10%)
print_r($cart->getTotal());         // 416 (380 + 36)
```

**Note:** Based on the calculation method of the built-in tax system, if this action applies to an item that is set to be non-taxable, this action is also not taxable.

**Example:**

```php
$cart = Cart::name('shopping')->useBuiltinTax(true);
$item = $cart->addItem([
    'id'       => 1,
    'title'    => 'Example product',
    'quantity' => 2,
    'price'    => 200,
    'taxable'  => false // look at here
]);

$action = $item->applyAction([
    'group' => 'discount',
    'id'    => 1,
    'title' => 'Discount 10%',
    'value' => '-10%',
    'rules' => [
        'taxable' => true // look at here
    ]
]);

$tax = $cart->applyTax([
    'id'    => 1,
    'title' => 'VAT 10%',
    'rate'  => 10
]);

print_r($action->isTaxable() ? 'True' : 'False'); // False
print_r($cart->getSubtotal());                    // 360
print_r($cart->getTaxableAmount());               // 0
print_r($cart->getTaxAmount());                   // 0
print_r($cart->getTotal());                       // 360
```

#### The order of applying
As you have known from the `rules` attribute guide, the order of applying affects the calculation of the amount of an action unless you set the `include_calculations` rule for all actions to `null`. The order of applying an action depends on when you use the `applyAction()` method in your source code and the order of the action group.

By default, this package does not specify the order of any action groups, that means no groups will be prioritized. Now, to specify the order of the group, you have two ways:

- Solution 1: Set `action_groups_order` entry in the configuration file (see [here](https://github.com/JackieDo/Laravel-Cart/wiki/Install-and-Config#action-groups-order)). This setting will apply to all carts when initialized.
- Solution 2: Set action groups order on the fly for each cart using the `setActionGroupsOrder()` method with the syntax:

```php
/**
 * Set action groups order for the cart
 *
 * @param  array $order The action groups order
 *
 * @return $this
 */
public function setActionGroupsOrder(array $order = []);
```

**Example:**

```php
$cart = Cart::name('shopping');

$cart->setActionGroupsOrder([
    'seller_discount',
    'exchange_floor_discount',
    'service_charge',
    // ...
]);

$action1 = $cart->applyAction([
    'id'    => 1,
    'group' => 'exchange_floor_discount',
    // ...
]);

$action2 = $cart->applyAction([
    'id'    => 2,
    'group' => 'seller_discount',
    // ...
]);

// $action2 will be considered to be applied before $action1
print_r($action1->isPreviousOf($action2) ? 'True' : 'False'); // False
print_r($action1->isBehindOf($action2) ? 'True' : 'False');   // True
```

**Note:**
- You can set the order of action group at any time.
- This setting simply specifies the priority of the action groups by listing the group names in descending order of priority.

## Eloquent model association
A special feature of Laravel Cart is association an Eloquent model with the cart item in the cart. Let's say you have a `Product` model in your application. With this feature, you can tell the cart that an item in the cart, is associated to a instance `Product` model. That way, you can access your instance of model right from instance of the cart item!

To be ready for this, Laravel Cart has one interface (with namespace is `Jackiedo\Cart\Contracts\UseCartable`) and one trait (with namespace is `Jackiedo\Cart\Traits\CanUseCart`). The rest is you just apply for your Eloquent model.

### Preparing for association:
It's easily to do this. Your Eloquent model just only need implements the `UseCartable` interface and use the `CanUseCart` trait.

```php
<?php namespace YourNamespace;

use Illuminate\Database\Eloquent\Model;

use Jackiedo\Cart\Contracts\UseCartable; // Interface
use Jackiedo\Cart\Traits\CanUseCart;     // Trait

class YourEloquent extends Model implements UseCartable {
    use CanUseCart;
    // ...
}

```

### Make an association
If your model implemented the UseCartable interface and you uses your model to add the item to the cart, it will associate automatically.

```php
/**
 * Add an item into the items container
 *
 * @param  array   $attributes The item attributes
 * @param  boolean $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Item|null
 */
Cart::addItem([
    'model' => $yourEloquent,
    // ...
]);
```

Or, with another way:

```php
/**
 * Add the UseCartable item to the cart
 *
 * @param  Jackiedo\Cart\Cart|string $cartOrName The cart instance or the name of the cart
 * @param  array                     $attributes The additional attributes
 * @param  boolean                   $withEvent  Enable firing the event
 *
 * @return Jackiedo\Cart\Item|null
 */
YourEloquent::addToCart($cartOrName, array $attributes = [], $withEvent = true)
```

Example:

```php
// Get your model
$model = YourEloquent::find(1);

// Add 5 items of this model to the cart
$cartItem = Cart::name('shopping')->addItem([
    'model'    => $model,
    'quantity' => 5
]);

// Or you can do this by another way
$cartItem = $model->addToCart('shopping', [
    'quantity' => 5
]);
```

Do you remember that the added item instance has an attribute called `associated_class`? Now when you retrieve this attribute (`$cartItem->getAssociatedClass()`), you will see the name of the class that this item associated with. Furthermore, now you can be able to directly access your model from this item instance through the `getModel()` method. Example:

```php
$model = $cartItem->getModel(); // Retrieve your eloquent model from the added item
```

You can also do this through the `Details` instance of this item:

```php
$model = $cartItem->getDetails()->model;
```

### Configuration for association
When your model implemented the UseCartable interface and you uses your model to add the item to the cart, Laravel Cart will get automatically the `title`, `price` and `id` attributes in your Eloquent model to use for inserting item to the cart.

But if your Eloquent model doesn't have these attributes (for example, your model field used to store product's name is not a `title` but `name`), you need to reconfigure it so that automatic information retrieval is done correctly. You can do this easily by placing your Eloquent model in two attributes:

```php
<?php namespace YourNamespace;

use Illuminate\Database\Eloquent\Model;
use Jackiedo\Cart\Contracts\UseCartable;
use Jackiedo\Cart\Traits\CanUseCart;

class YourEloquent extends Model implements UseCartable {
    use CanUseCart;

    protected $cartTitleField = 'name';        // Your correctly field for product's title
    protected $cartPriceField = 'unit_price';  // Your correctly field for product's price
    // ...
}

```

### Some other methods for associated model

```php
/**
 * Determines the UseCartable item has in the cart
 *
 * @param  Jackiedo\Cart\Cart|string $cartOrName The cart instance or the name of the cart
 * @param  array                     $filter     Array of additional filter
 *
 * @return boolean
 */
public function hasInCart($cartOrName, array $filter = []);

/**
 * Get all the UseCartable item in the cart
 *
 * @param  Jackiedo\Cart\Cart|string $cartOrName The cart instance or the name of the cart
 *
 * @return array
 */
public function allFromCart($cartOrName);
```

Example:

```php
$product = YourEloquent::find(1);

return ($product->hasInCart('shopping')) ? 'Yes' : 'No';
```

## Event and listener
The Laravel Cart package has events build in. Currently, there are 26 events available for you to listen for.

| Event Name             | Fired                                                    | Parameters              |
| ---------------------- | -------------------------------------------------------- | ----------------------- |
| *cart.item.adding*     | When an item is being added to the cart.                 | ($item)                 |
| *cart.item.added*      | When an item was added to the the cart.                  | ($item)                 |
| *cart.item.updating*   | When an item in the cart is being updated.               | (&$attributes, $item)   |
| *cart.item.updated*    | When an item in the cart was updated.                    | ($item)                 |
| *cart.item.removing*   | When an item is being removed from the cart.             | ($item)                 |
| *cart.item.removed*    | When an item was removed from the cart.                  | ($itemHash, $cart)      |
| *cart.item.clearing*   | When all items is being removed from the cart.           | ($cart)                 |
| *cart.item.cleared*    | When all items was removed from the cart.                | ($cart)                 |
| *cart.tax.applying*    | When a tax is being applied to the cart.                 | ($tax)                  |
| *cart.tax.applied*     | When a tax was applied to the the cart.                  | ($tax)                  |
| *cart.tax.updating*    | When a tax in the cart is being updated.                 | (&$attributes, $tax)    |
| *cart.tax.updated*     | When a tax in the cart was updated.                      | ($tax)                  |
| *cart.tax.removing*    | When a tax is being removed from the cart.               | ($tax)                  |
| *cart.tax.removed*     | When a tax was removed from the cart.                    | ($taxHash, $cart)       |
| *cart.tax.clearing*    | When all taxes is being removed from the cart.           | ($cart)                 |
| *cart.tax.cleared*     | When all taxes was removed from the cart.                | ($cart)                 |
| *cart.action.applying* | When an action is being applied to the cart or item.     | ($action)               |
| *cart.action.applied*  | When an action was applied to the the cart or item.      | ($action)               |
| *cart.action.updating* | When an action in the cart or item is being updated.     | (&$attributes, $action) |
| *cart.action.updated*  | When an action in the cart or item was updated.          | ($action)               |
| *cart.action.removing* | When an action is being removed from the cart or item.   | ($action)               |
| *cart.action.removed*  | When an action was removed from the cart or item.        | ($actionHash, $cart)    |
| *cart.action.clearing* | When all actions is being removed from the cart or item. | ($cart)                 |
| *cart.action.cleared*  | When all actions was removed from the cart or item.      | ($cart)                 |
| *cart.destroying*      | When a cart is being destroyed.                          | ($cart)                 |
| *cart.destroyed*       | When a cart was destroyed.                               | ()                      |

For example, we can listen events in the boot method of your `EventServiceProvider`.

```php
<?php

namespace App\Providers;

use Illuminate\Auth\Events\Registered;
use Illuminate\Auth\Listeners\SendEmailVerificationNotification;
use Illuminate\Foundation\Support\Providers\EventServiceProvider as ServiceProvider;
use Illuminate\Support\Facades\Event;

class EventServiceProvider extends ServiceProvider
{
    // ...

    /**
     * Register any other events for your application.
     *
     * @return void
     */
    public function boot()
    {
        parent::boot();

        Event::listen('cart.item.added', function ($item) {
            if ($item->getQuantity() >= 2) {
                $item->applyAction([
                    // ...
                ]);
            }
        });

        // ...
    }

    // ...
}
```

**Note:**
- These events can be disabled by passing the `$withEvent` parameter with a value of `false` to the corresponding methods. Example: `$cart->addItem([...], false);`
- The parameters of events are actual entities. Be careful when working with them. It is possible to change the values ​​in the cart.
- See more about Laravel Events [here](https://laravel.com/docs/7.x/events).

## Exceptions
The Laravel Cart package will throw exceptions if something goes wrong. This way it's easier to debug your code using the Laravel Cart package or to handle the error based on the type of exceptions. The Laravel Cart packages can throw the following exceptions:

| Exception                    | Reason                                                                              |
| ---------------------------- | ----------------------------------------------------------------------------------- |
| *InvalidArgumentException*   | When you missed or entered invalid data into the required arguments of the methods. |
| *InvalidAssociatedException* | When the associated class of the cart item doesn't exist.                           |
| *InvalidModelException*      | When the associated model of the cart item doesn't exist.                           |
| *InvalidCartNameException*   | When you name the cart or group with a string that is not allowed.                  |
| *InvalidHashException*       | When the hash code information you provided doesn't exist.                          |
| *UnknownCreatorException*    | When you retrieve an instance that does not exist in the cart.                      |
