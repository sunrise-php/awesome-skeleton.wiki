Go to the temporary directory:

```bash
cd /tmp
```

Download the latest version of RoadRunner for your OS from [the page](https://github.com/spiral/roadrunner/releases):

```bash
wget https://github.com/spiral/roadrunner/releases/download/v1.3.0/roadrunner-1.3.0-linux-amd64.tar.gz
```

Unzip the downloaded archive:

```bash
tar -xzf roadrunner-1.3.0-linux-amd64.tar.gz
```

Move the downloaded RoadRunner instance to the directory `/usr/local/bin` for to install RoadRunner globally:

```bash
mv roadrunner-1.3.0-linux-amd64/rr /usr/local/bin
```

Check that everything worked out:

```bash
cd ~ && rr
```