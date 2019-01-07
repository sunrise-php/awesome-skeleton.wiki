### Install middleware

> Learn more about [the middleware](https://github.com/middlewares/trailing-slash)

```bash
composer require middlewares/trailing-slash
```

### Using

Path of a route should be as:

```php
/**
 * @Route(
 *   id="test",
 *   path="/test(/)",
 *   methods={"GET"}
 * )
 */
class TestController implements MiddlewareInterface
{
    // some code
}
```

Open the `public/index.php` and add to the file the following code before running the application:

```php
$container->get(Sunrise\Http\Router\RouterInterface::class)
->addMiddleware((new Middlewares\TrailingSlash(false))->redirect());
```