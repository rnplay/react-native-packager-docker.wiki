# Login

Login to the server: ssh app@hetzner.rnplay.org

# Update package.json dependencies

Update these dependencies in this repo as needed. For example, updated versions of native modules.

Make sure these dependencies are *the same* as in the RNPlayNative app package.json.

Then run

```
sudo ./build -v 0.17.0
```

This creates a Docker image for the 0.17 build.

# Update rnplay's docker config

Edit this file, copying previous packager entries to a new one with the RN version values updated.

https://github.com/rnplay/rnplay-web/blob/master/config/docker/production.yml

# Run `docker-compose` to start the packager

Run the following command from the ~app/rails/rnplay directory.

```
sudo docker-compose up -d
```