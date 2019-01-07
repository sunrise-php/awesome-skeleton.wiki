### Install middleware

> Learn more about [the middleware](https://github.com/middlewares/encoder)

```bash
composer require middlewares/encoder
```

### Encode all content

Open the `public/index.php` and add the following code before running the application:

```php
$container->get(Sunrise\Http\Router\RouterInterface::class)
->addMiddleware(new Middlewares\GzipEncoder());
```

### Encode route content only

```php
/**
 * @Route(
 *   id="test",
 *   path="/test",
 *   methods={"GET"},
 *   before={
 *     "Middlewares\GzipEncoder"
 *   }
 * )
 */
class TestController implements MiddlewareInterface
{
    // some code
}
```