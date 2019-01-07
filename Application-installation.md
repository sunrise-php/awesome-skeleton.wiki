> If you have not installed composer, [install it](https://github.com/sunrise-php/awesome-skeleton/wiki/Composer-installation)

Go to the directory with your projects:

> Project directories are different for everyone. For example, I have locally this `/usr/local/var/www/<company>/<project>`, and on remote servers this is `/var/www/<project>`

```bash
cd /var/www
```

Application installation process:

> `<project-name>` this is the directory name where the application will be installed

```bash
composer create-project sunrise/awesome-skeleton <project-name>
```

Go to the directory with the application:

```bash
cd <project-name>
```

Application run process:

```bash
php -S 0.0.0.0:8080 public/index.php
```

Make sure everything worked out:

```bash
curl -X GET http://0.0.0.0:8080/
```