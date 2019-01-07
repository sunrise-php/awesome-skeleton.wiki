Go to the directory `/usr/local/bin` to install the composer globally:

```bash
cd /usr/local/bin
```

Follow the [official documentation](https://getcomposer.org/doc/faqs/how-to-install-composer-programmatically.md). After installation, rename the composer executable file:

```bash
mv composer.phar composer
```

Check that everything worked out:

```bash
cd ~ && composer --version
```
