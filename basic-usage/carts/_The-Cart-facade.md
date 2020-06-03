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
