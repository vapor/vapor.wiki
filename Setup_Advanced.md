## Automatic Startup

To automatically start your web app when the server boots, add the following file to your init directory.

`/etc/init/vapor-example.conf `

```conf
description "Vapor Example"

start on startup

exec /home/<USERNAME>/vapor-example/.build/release/VaporApp --port=80 --workDir=/home/<USERNAME>/vapor-example
```

Now you can run the following command to boot your server in the background

```shell
sudo start vapor-example
```

The following script may be useful for updates.

```shell
git pull
swift build --configuration release
sudo stop vapor-example
sudo start vapor-example
```

### Ports

Checkout `ufw` for help opening ports for your Vapor app to connect to.

```shell
sudo apt-get install ufw
```

# Heroku

To deploy on Heroku, one can use [Kyle Fuller's Heroku buildpack](https://github.com/kylef/heroku-buildpack-swift) which works out of the box with the `vapor-example`.