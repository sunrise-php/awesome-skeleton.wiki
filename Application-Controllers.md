### Simple controller

```php
declare(strict_types=1);
namespace App\Http\Controller;

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;

/**
 * @Route(
 *   id="test",
 *   path="/test",
 *   methods={"GET"}
 * )
 */
class TestController implements MiddlewareInterface
{
    public function process(
        ServerRequestInterface $request,
        RequestHandlerInterface $handler) : ResponseInterface
    {
    	$response = $handler->handle($request);

    	$response->getBody()->write(\sprintf("route: %s\n",
    		$request->getAttribute('@route')
    	));

    	return $response;
    }
}
```

```bash
curl -X GET 0.0.0.0:8080/test
```

### Route with attributes

```php
/**
 * @Route(
 *   id="test",
 *   path="/test/{foo}",
 *   methods={"GET"}
 * )
 */
class TestController implements MiddlewareInterface
{
    public function process(
        ServerRequestInterface $request,
        RequestHandlerInterface $handler) : ResponseInterface
    {
        $response = $handler->handle($request);

        $response->getBody()->write(\sprintf("route: %s; foo: %s\n",
            $request->getAttribute('@route'),
            $request->getAttribute('foo')
        ));

        return $response;
    }
}
```

```bash
curl -X GET 0.0.0.0:8080/test/bar
```

### Route with regular expression

```php
/**
 * @Route(
 *   id="test",
 *   path="/test/{id<\d+>}",
 *   methods={"GET"}
 * )
 */
class TestController implements MiddlewareInterface
{
    public function process(
        ServerRequestInterface $request,
        RequestHandlerInterface $handler) : ResponseInterface
    {
        $response = $handler->handle($request);

        $response->getBody()->write(\sprintf("route: %s; id: %d\n",
            $request->getAttribute('@route'),
            $request->getAttribute('id')
        ));

        return $response;
    }
}
```

```bash
curl -X GET 0.0.0.0:8080/test/100
```

```bash
curl -X GET 0.0.0.0:8080/test/foo
```

### Route with optional attributes

```php
/**
 * @Route(
 *   id="test",
 *   path="/test(/{year<\d{4}>}(/{month<\d{2}>}(/{day<\d{2}>})))",
 *   methods={"GET"}
 * )
 */
class TestController implements MiddlewareInterface
{
    public function process(
        ServerRequestInterface $request,
        RequestHandlerInterface $handler) : ResponseInterface
    {
        $response = $handler->handle($request);

        $response->getBody()->write(\sprintf("route: %s; year: %s; month: %s; day: %s\n",
            $request->getAttribute('@route'),
            $request->getAttribute('year', 'undefined'),
            $request->getAttribute('month', 'undefined'),
            $request->getAttribute('day', 'undefined')
        ));

        return $response;
    }
}
```

```bash
curl -X GET 0.0.0.0:8080/test
```

```bash
curl -X GET 0.0.0.0:8080/test/1990
```

```bash
curl -X GET 0.0.0.0:8080/test/1990/03
```

```bash
curl -X GET 0.0.0.0:8080/test/1990/03/23
```

### Route with several methods

```php
/**
 * @Route(
 *   id="test",
 *   path="/test",
 *   methods={"GET", "POST", "PATCH", "DELETE"}
 * )
 */
class TestController implements MiddlewareInterface
{
    public function process(
        ServerRequestInterface $request,
        RequestHandlerInterface $handler) : ResponseInterface
    {
        $response = $handler->handle($request);

        $response->getBody()->write(\sprintf("route: %s; method: %s\n",
            $request->getAttribute('@route'),
            $request->getMethod()
        ));

        return $response;
    }
}
```

```bash
curl -X GET 0.0.0.0:8080/test
```

```bash
curl -X POST 0.0.0.0:8080/test
```

```bash
curl -X PATCH 0.0.0.0:8080/test
```

```bash
curl -X DELETE 0.0.0.0:8080/test
```

### Route with middlewares

```php
/**
 * @Route(
 *   id="test",
 *   path="/test",
 *   methods={"GET"},
 *   before={
 *     "App\Http\Middleware\FooMiddleware",
 *     "App\Http\Middleware\BarMiddleware"
 *   },
 *   after={
 *     "App\Http\Middleware\BazMiddleware",
 *     "App\Http\Middleware\QuxMiddleware"
 *   }
 * )
 */
class TestController implements MiddlewareInterface
{
    // some code
}
```

`@Route.before` this is annotation option must be contain middleware queue that will be runs **before** the controller runs.

`@Route.after` this is annotation option must be contain middleware queue that will be runs **after** the controller runs.

### Dependency Injection in controllers

#### Logger

```php
use Psr\Log\LoggerInterface;

/**
 * @Route(
 *   id="test",
 *   path="/test",
 *   methods={"GET"}
 * )
 */
class TestController implements MiddlewareInterface
{
    /**
     * @Inject
     * 
     * @var LoggerInterface
     */
    protected $logger;

    public function process(
        ServerRequestInterface $request,
        RequestHandlerInterface $handler) : ResponseInterface
    {
        $this->logger->debug('foo bar');

        return $handler->handle($request);
    }
}
```

```bash
curl -X GET http://0.0.0.0:8080/test
```

```bash
tail -1 app.log
```

#### Entity Manager

```php
use Doctrine\ORM\EntityManager;

/**
 * @Inject
 *
 * @var EntityManager
 */
protected $entityManager;

public function process(
    ServerRequestInterface $request,
    RequestHandlerInterface $handler) : ResponseInterface
{
    // some code

    $this->entityManager->persist($entity);
    $this->entityManager->flush();

    // some code
}
```

#### Your dependencies

Just register your dependencies in `config/definitions.php` and use the new dependencies also as shown in the examples above.

[Learn the structure of the application](https://github.com/sunrise-php/awesome-skeleton/wiki/Application-Structure-Description)
