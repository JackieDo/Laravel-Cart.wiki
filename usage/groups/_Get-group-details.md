Just like the cart instance, we can also retrieve detailed information of the cart group as a Laravel Collection with the following syntax:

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
