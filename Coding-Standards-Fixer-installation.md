Go to the directory `/usr/local/bin` to install the fixer globally:

```bash
cd /usr/local/bin
```

Download the latest version of the `php-cs-fixer.phar` from [the page](https://github.com/FriendsOfPHP/PHP-CS-Fixer/releases):

```bash
wget https://github.com/FriendsOfPHP/PHP-CS-Fixer/releases/download/v2.14.0/php-cs-fixer.phar
```

Rename the file:

```bash
mv php-cs-fixer.phar php-cs-fixer
```

Set the file permissions:

```bash
chmod 0755 php-cs-fixer
```

Check that everything worked out:

```bash
cd ~ && php-cs-fixer --version
```