Installation
------------

You can install the component in 2 different ways:

* Install it via Composer 
```php
$ composer require stackframework/dependency-injection
```
* Use the official Git repository (https://github.com/stackframework/dependency-injection).

Container Instantiation
-----------

We instantiate a Container like so:

```php
use Stack\DependencyInjection\ContainerBuilder;

$builder   = new ContainerBuilder();
$container = $builder->build();
```