### Install middleware

> Learn more about [the middleware](https://github.com/middlewares/referrer-spam)

```bash
composer require middlewares/referrer-spam
```

### Using

Open the `public/index.php` and add to the file the following code before running the application: 

```php
$container->get(Sunrise\Http\Router\RouterInterface::class)
->addMiddleware(new Middlewares\ReferrerSpam());
```