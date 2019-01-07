### Install Sunrise Header Kit

> Learn more about [Sunrise Header Kit](https://github.com/sunrise-php/http-header-kit)

```bash
composer require sunrise/http-header-kit
```

### Using

```php
use Sunrise\Http\Header\HeaderSetCookie;

public function process(
    ServerRequestInterface $request,
    RequestHandlerInterface $handler) : ResponseInterface
{
    // some code

    $header = new HeaderSetCookie('foo', 'bar', new \DateTime('+1 hour'));
    $response = $header->addToMessage($response);

    // some code
}
```
