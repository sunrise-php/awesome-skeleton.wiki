Go to the directory `/usr/local/bin` to install the sniffer globally:

```bash
cd /usr/local/bin
```

Download the latest version of the `phpcs.phar` from [the page](https://github.com/squizlabs/PHP_CodeSniffer/releases):

```bash
wget https://github.com/squizlabs/PHP_CodeSniffer/releases/download/3.4.0/phpcs.phar
```

Rename the file:

```bash
mv phpcs.phar phpcs
```

Set the file permissions:

```bash
chmod 0755 phpcs
```

Check that everything worked out:

```bash
cd ~ && phpcs --version
```