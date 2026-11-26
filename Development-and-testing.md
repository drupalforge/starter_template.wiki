# Development and testing

Run your template from source and verify the installation before publishing
it. Choose one of the source-based environments below; if you publish a quick
start image, test that separately too. The starter's examples assume a
Composer project with a `web` document root; adjust the configuration and
initialization scripts for a different project. A codebase with only the
starter's `.devpanel` directory does not automatically include the starter's
`.devcontainer` or `.ddev` configuration; add and adapt those files if you
want to use the corresponding examples.

The starter performs a clean Drupal install with the admin password `admin`.

## Local or Codespaces dev container

The starter includes dev container configurations using DevPanel PHP base
images and a MySQL container.

1. For local development, install Docker, VS Code, and the
   [Dev Containers extension](https://code.visualstudio.com/docs/devcontainers/containers).
   Clone and open your template repository in VS Code, then run **Dev
   Containers: Reopen in Container** and select a configuration.
2. Alternatively, create a [GitHub Codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository)
   for your template repository and branch.
3. Use the default configuration or select a PHP-version configuration from
   `.devcontainer` supported by your project. In Codespaces, select the dev
   container configuration when creating the Codespace. To change it locally,
   reopen the folder locally and run **Dev Containers: Reopen in Container**
   again.
4. On the first VS Code attachment, press Enter to skip customization or choose
   to set script debugging and the Composer project. Skipping uses the
   `DEBUG_SCRIPT` and `PROJECT` environment variables, defaulting to debugging
   off and `drupal/recommended-project`. The project is used only when
   `composer.json` does not already exist. Each prompt times out after 10
   seconds; the default is used when no input is received.
5. Wait for initialization to finish, then open the forwarded port 80 in your
   browser and check the site.

Initialization requires an interactive terminal and a tool that runs the
post-attach command. It runs once per container after a successful setup;
rebuilding the container prompts again. If setup fails or input is cancelled,
reattach to retry. Other tools supporting
[dev containers](https://containers.dev/supporting) can be used if they meet
these requirements.

## DDEV

1. Install [DDEV and its prerequisites](https://docs.ddev.com/en/stable/users/install/ddev-installation/),
   then clone your template repository and open a terminal in its root.
2. Review `.ddev/config.yaml` for the PHP version and document root required
   by your project. The starter uses PHP 8.5 and `web`; its MySQL 8.0 database
   is configured to match DevPanel.
3. Start the project:

   ```sh
   ddev start
   ```

   The starter's `post-start` hook runs `.devpanel/init.sh`. It creates the
   default Composer project if `composer.json` is absent, installs
   dependencies, and installs Drupal or updates its database. The hook runs
   on subsequent starts too and runs `composer update`.
4. Open the site with `ddev launch`. Use `ddev ssh` for a shell in the web
   container, or prefix commands with `ddev`, for example `ddev drush status`.
   Stop the environment with `ddev stop` when finished.

## DevPanel with a base PHP image

1. Push your template repository and branch to your Git provider. Sign in to
   the [DevPanel console](https://console.devpanel.com/) and create a project
   linked to that existing repository. See the
   [DevPanel first application guide](https://docs.devpanel.com/guide/first-app).
2. Configure the project or app to use a DevPanel PHP base image compatible
   with your template, such as `devpanel/php:8.5-base`, rather than a
   pre-deployed quick-start image. Deploy the branch as an app with a database
   and files from scratch.
3. Check the deployment and initialization logs, then open the app's URL.
4. Use the app's VS Code tool or terminal to develop and inspect the app.
   Commit and push your template changes, then deploy or update the test app
   as appropriate for your DevPanel Git configuration.

This source-based test does not replace setting up the published DevPanel
template or testing a launch from the Drupal Forge template page.

## Test a quick start image

If you publish a quick start image, test it separately from the source-based
environments above. See
[Testing a quick start image](Testing-a-quick-start-image) for a dev container
configuration and instructions.

## Verify changes

In the environment you chose, confirm that initialization completes, Drupal
opens, and you can sign in. Exercise your template's intended functionality
and run its applicable tests. Check `logs/init-*.log` and the environment's
startup logs if initialization fails. The starter's initialization runs
Composer without development dependencies; install them separately if your
tests require them.
