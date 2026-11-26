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
`YOUR_IMAGE:TAG` in **both** services with the published image and tag. The
example extends the starter's `app` and `init-source-code` base services;
`.devcontainer/base/docker-compose.db.yml` remains unchanged.

```yaml
include:
  - base/docker-compose.db.yml

services:
  app:
    extends:
      file: base/docker-compose.app.yml
      service: app
    image: YOUR_IMAGE:TAG
    depends_on:
      init-source-code:
        condition: service_completed_successfully

  init-source-code:
    extends:
      file: base/docker-compose.app.yml
      service: init-source-code
    image: YOUR_IMAGE:TAG
```

Other dev container configurations can opt in by extending
`init-source-code`, setting the same image on both services, and declaring the
app's dependencies in their own Compose files. The base initialization service
depends on a healthy `db`; configurations that do not extend it continue to run
without the initialization service.

Remove `postAttachCommand` from `.devcontainer/devcontainer.json`: the image
already contains the installed site, so the starter's source initialization
should not run again. The image must contain the starter-compatible
`.devpanel/init-container.sh` and database dump. Once MySQL is healthy,
`init-source-code` imports the dump and syncs the image's files into the
checkout; the app starts after that service finishes. You can develop and use
Git in the dev container after initialization. Adjust paths and database
settings if your template differs from the starter.

The image's `.devpanel/init-container.sh` skips the sync when
`.devpanel/init-container.sh` exists in the checkout. The initialization
service runs `.devcontainer/init-source-code.sh` from the checkout. That
script stashes any changes to the checkout's `.devpanel/init-container.sh`
before removing it, then restores it and reapplies those changes on exit,
including if initialization fails. Do not edit `.devpanel/init-container.sh`
or change the Git stash during initialization.

If the container is interrupted, recover `.devpanel/init-container.sh` before
retrying. Check `git stash list` for a `pre-image-sync-` entry with the relevant
UTC timestamp and unique suffix. The following commands restore the staged
and working-tree versions separately from the most recent stash, without
applying other changes. Replace `stash@{0}` with the matching entry if
necessary:

```sh
git restore --source='stash@{0}^2' --staged -- .devpanel/init-container.sh
git restore --source='stash@{0}' --worktree -- .devpanel/init-container.sh
```

If no stash was created, restore the file from `HEAD` instead. These commands
overwrite the file and its staged state, so preserve any changes made after
the interruption first. After verifying the restored changes, remove the
matching stash with:

```sh
git stash drop 'stash@{0}'
```

Apart from that temporary replacement, the sync does not overwrite existing
files or copy `.git`. Existing checkout files and generated dependencies
therefore take precedence over the image; this lets you keep local changes,
but may not represent a clean image. For strict image verification, use a
separate clean checkout with no previously generated app files. The service
does not stash other files or reset or clean the checkout.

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
