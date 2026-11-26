# Testing a quick start image

Test a published quick start image in a local or Codespaces dev container
before publishing the template. This example adapts the starter's default
`.devcontainer` configuration. It uses the image for both the app and an
initialization service, and the starter's MySQL service for the database.

## Prepare the test

1. [Build and publish the image](Home#publish-a-quick-start-image-optional).
   Note its repository and tag, and authenticate Docker to the registry if
   the image is private.
2. Open your existing Git checkout or Codespace on the template branch. Back
   up your work before testing. Use a fresh dev container and database so an
   existing Drupal database does not prevent the image's database dump from
   being imported.

## Configure the dev container

Replace `.devcontainer/docker-compose.yml` with the following. Replace
`YOUR_IMAGE:TAG` in **both** services with the published image and tag, and
set `DP_APP_ID` for your template. The example retains the starter's
`.devcontainer/base/docker-compose.db.yml` unchanged.

```yaml
include:
  - base/docker-compose.db.yml

services:
  app:
    image: YOUR_IMAGE:TAG
    environment:
      DP_APP_ID: 'starter_template'
      APP_ROOT: '/var/www/html'
      WEB_ROOT: '/var/www/html/web'
      UNZIPOPT: '-o -DD'
      CODES_USER_DATA_DIR: '/var/www/html/.vscode'
      CODES_WORKING_DIR: '/var/www/html'
      APACHE_RUN_USER: 'www'
      APACHE_RUN_GROUP: 'www'
      COMPOSER_HOME: '/home/www/.config/composer'
      CODES_ENABLE: 'no'
      DRUPALFORGE_DEVCONTAINER: 'true'
      DB_HOST: db
      DB_PORT: 3306
      DB_ROOT_PASSWORD: root
      DB_NAME: drupaldb
      DB_USER: user
      DB_PASSWORD: password
      DB_DRIVER: mysql
    volumes:
      - "..:/var/www/html"
    depends_on:
      db:
        condition: service_healthy
      init-source-code:
        condition: service_completed_successfully

  init-source-code:
    image: YOUR_IMAGE:TAG
    environment:
      APP_ROOT: /var/www/html
      DB_SYNC_VOL: 'yes'
      DRUPALFORGE_DEVCONTAINER: 'true'
      DB_HOST: db
      DB_PORT: 3306
      DB_ROOT_PASSWORD: root
      DB_NAME: drupaldb
      DB_USER: user
      DB_PASSWORD: password
      DB_DRIVER: mysql
    entrypoint:
      - /bin/bash
      - -c
      - |
        set -eu
        cd /var/www/build
        backup=$$(mktemp)
        cp -p .devpanel/init-container.sh "$$backup"
        restore_marker() {
          rm -f .devpanel/init-container.sh
          cp -p "$$backup" .devpanel/init-container.sh
          rm -f "$$backup"
        }
        trap restore_marker EXIT
        rm .devpanel/init-container.sh
        "$$APP_ROOT"/.devpanel/init-container.sh
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - "..:/var/www/build"
```

Replace `.devcontainer/devcontainer.json` with:

```json
{
    "name": "Quick start image test",
    "dockerComposeFile": "docker-compose.yml",
    "service": "app",
    "workspaceFolder": "/var/www/html",
    "shutdownAction": "stopCompose",
    "forwardPorts": [80],
    "remoteUser": "www"
}
```

There is no `postAttachCommand`: the image already contains the installed
site, so the starter's source initialization should not run again. The
image must contain the starter-compatible `.devpanel/init-container.sh` and
database dump. Once MySQL is healthy, `init-source-code` imports the dump and
syncs the image's files into the checkout; the app starts after that service
finishes. Both services mount the same checkout, so you can continue
developing and use Git in the dev container. Adjust paths and database
settings if your template differs from the starter.

The starter's sync runs only when `.devpanel/init-container.sh` is absent
from the destination. The example temporarily saves and removes that file,
then restores it on exit, including if initialization fails. Avoid editing
the file while initialization is running. An interrupted container may
require restoring it from a backup.

The sync does not overwrite existing files or copy `.git`. Existing checkout
files and generated dependencies therefore take precedence over the image;
this lets you keep local changes, but may not represent a clean image. For
strict image verification, use a separate clean checkout with no previously
generated app files. The example does not stash, reset, or clean Git files.

## Run and verify

1. Open the default configuration in a local dev container or rebuild the
   Codespace using it. See [Development and testing](Development-and-testing)
   for the local and Codespaces prerequisites.
2. Check the container logs if initialization fails. Once it completes, open
   forwarded port 80 and sign in. Verify the expected configuration, content,
   uploaded files, and key functionality.
3. To verify the published launch path, set up the DevPanel template and
   Drupal Forge page, then launch a fresh app from that page and repeat the
   checks.
