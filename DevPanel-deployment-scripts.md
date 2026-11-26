# DevPanel deployment scripts

The starter's `.devpanel` directory contains deployment and initialization
files. To build DevPanel launch support into a codebase, copy the directory
from the [starter template](https://github.com/drupalforge/starter_template/tree/main/.devpanel)
into the root of the code repository if it is not already present, and adapt
it there. Review any existing deployment files before copying so you do not
overwrite project-specific changes.

The authoritative documentation for these files is the `.devpanel/README.md`
in your template repository. Consult and update it as you adapt the scripts.
For the original files, see the
[starter's `.devpanel` README](https://github.com/drupalforge/starter_template/blob/main/.devpanel/README.md).

The direct entry points include:

- `init.sh`: non-registry startup and image-build initialization.
- `init-container.sh`: registry-mode startup in a separate container, with
  the app root mounted at `/var/www/build`. This leaves the image contents
  accessible at `/var/www/html` so database dumps can be imported and files
  restored from the image.
- `re-config.sh`: DevPanel configuration changes and deployments.
- `create_quickstart.sh`: quick start image preparation by the publish workflow.

Review `.devpanel/init.sh` for your project's install and update requirements.
The starter runs `composer update` without development dependencies and
requires Drush and a writable `logs` directory. Adapt these assumptions to
your project. If the repository supplies its own `composer.json`,
initialization skips `.devpanel/composer_setup.sh`, including its setup of the
Drupal settings patch. Ensure your project's Drupal settings load
`settings.devpanel.php` when appropriate; check the patch and settings
against the project, especially if its document root is not `web`.
