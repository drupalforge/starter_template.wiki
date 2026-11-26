<a href="https://www.drupalforge.org/">
  <img src="https://raw.githubusercontent.com/drupalforge/.github/main/assets/brand/logo/drupalforge-horizontal.svg" alt="Drupal Forge" height="100px" />
</a>
<br />
<br />

## Create a site template

Create a Drupal Forge site template in one of three ways:

- **Separate launch wrapper:** Create a repository from the
  [starter template](https://github.com/new?template_name=starter_template&template_owner=drupalforge)
  that initializes an app from a separate project. The wrapper and the
  project's source repository are maintained separately.
- **Built-in deployment support:** Keep the application code and `.devpanel`
  files in the same repository. You can copy and adapt the starter's
  [`.devpanel`](https://github.com/drupalforge/starter_template/tree/main/.devpanel)
  files to an existing repository.
- **Export a site:** Use [DevPanel](https://console.devpanel.com/) to export a
  running site to a template. DevPanel creates a repository for the exported
  template.

All three approaches use the testing and publishing steps below.

## Track your progress

Once you have a GitHub template repository, create a setup issue using the
[Drupal Forge template setup checklist](https://github.com/drupalforge/.github/blob/main/.github/ISSUE_TEMPLATE/drupal-forge-setup.md).
GitHub saves checkbox changes in the issue for users with editing permission.

For repositories in the Drupal Forge organization without their own issue
templates, GitHub offers this checklist as an organization default. Enable
Issues in your repository settings if necessary, then select the checklist
from **Issues > New issue**.

For repositories outside the organization, or those with their own issue
templates, copy the checklist file to
`.github/ISSUE_TEMPLATE/drupal-forge-setup.md` in your repository and commit it,
or paste its checklist body into a new issue. If the repository is hosted
elsewhere, use the checklist in your issue tracker or another place where you
can track the work.

## Prepare the repository

Choose an approach to create or prepare the template repository.

### Create a separate launch wrapper

1. Create a repository from the starter template.
2. Choose how the wrapper retrieves and prepares the project. As supplied, the
   starter creates a Composer project and performs a clean Drupal install with
   a default admin password of `admin`.
   - `PROJECT` defaults to
     [drupal/recommended-project](https://www.drupal.org/docs/develop/using-composer/starting-a-site-using-drupal-composer-project-templates#s-drupalrecommended-project).
   - Set a different default in `.devpanel/composer_setup.sh`, or provide
     `PROJECT` as an environment variable.
   - To skip Composer project creation, add your own `composer.json` to the
     repository root.
   - To retrieve code another way, adapt `.devpanel/init.sh` and its supporting
     scripts. For example, a wrapper could clone a Git repository and link its
     code into the web root; adjust initialization and deployment settings for
     that project's layout.
3. Customize the example README to describe your template and how to launch it.
   Alternatively, use the Composer project's README and/or LICENSE when the
   starter creates `composer.json`:
   - In `.devpanel/composer_setup.sh`, remove the `rm -f` line to copy both, or
     remove only `${PROJECT#*/}/README*` or `${PROJECT#*/}/LICENSE*` from the
     line to copy one. The following `cp` command copies the files if the
     Composer project provides them.
   - Remove the starter files you want to replace with
     `git rm README.md LICENSE.md`; omit any file you will continue to
     maintain.
   - The root `.gitignore` ignores root files by default but explicitly includes
     `README.md` and `LICENSE.md`. Remove `!/README.md` and/or `!/LICENSE.md`
     for the files you want to copy. Commit the removal and the script and
     `.gitignore` changes.
   - The copied files will be in the app, not the GitHub repository. Check that
     the Composer project's README and license are appropriate for your
     template.
4. Review the [DevPanel deployment scripts](DevPanel-deployment-scripts) and
   adapt them to your template.

### Keep code and deployment support together

1. Create or use a repository for both the application code and the template
   configuration.
2. Add the starter's `.devpanel` directory if it is not already present, and
   adapt it to the project. See
   [DevPanel deployment scripts](DevPanel-deployment-scripts) for what to
   review, including Composer and Drupal settings.
3. Commit the deployment files alongside the code and document how to launch
   the template in the repository's README.

### Export a site from DevPanel

1. Open a running application in the
   [DevPanel console](https://console.devpanel.com/) and select **Export Site**,
   then **Export To Template**.

   ![Screen shot of DevPanel site export](https://github.com/user-attachments/assets/06ce96c4-6a8f-4586-8c67-daf633c2f175)

2. Enter the template name, repository name, and GitLab email. Set the other
   options as needed, then select **Create**.
3. Review the generated template and repository, including their contents and
   deployment configuration, before sharing them.

## Test the template

Before publishing, verify that the template installs cleanly and works as
intended. Repeat these checks as you make changes. See
[Development and testing](Development-and-testing) for environment options and
instructions.

## Publish a quick start image (optional)

A pre-deployed Docker image reduces the time needed to launch a site.

1. Add a build workflow from the GitHub **Actions** tab.
   - In the Drupal Forge organization, choose **Docker build and push
     template** from the
     [organization workflow templates](https://github.com/drupalforge/.github/tree/main/workflow-templates).
   - Otherwise, use the
     [Drupal Forge Docker Publish action](https://github.com/marketplace/actions/drupal-forge-docker-publish)
     and its reusable workflow.
2. Configure the `DOCKERHUB_USERNAME` repository variable and
   `DOCKERHUB_TOKEN` repository secret. Configure initialization secrets such
   as `DP_AI_VIRTUAL_KEY` or `COMPOSER_AUTH` only if your app needs them; never
   put their values in an issue or documentation.
3. Push to a branch configured in your workflow, or run the workflow manually,
   and confirm the image is published to Docker Hub. Images for the Drupal
   Forge organization are in its
   [Docker Hub account](https://hub.docker.com/u/drupalforge).

   For example:

   ```yaml
   name: Docker build and push template
   on:
     push:
       branches:
         - main
         - test/*
     workflow_dispatch:
   jobs:
     build-application:
       uses: drupalforge/docker_publish_action/.github/workflows/docker-publish.yml@main
       with:
         dockerhub_username: ${{ vars.DOCKERHUB_USERNAME }}
       secrets:
         dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
         init_env: |
           {
             "DP_AI_VIRTUAL_KEY": ${{ toJSON(secrets.DP_AI_VIRTUAL_KEY) }},
             "COMPOSER_AUTH": ${{ toJSON(secrets.COMPOSER_AUTH) }}
           }
   ```
4. [Test the quick start image](Testing-a-quick-start-image) before publishing
   the template.

## Set up the template in DevPanel

> **TODO:** Add the detailed DevPanel template setup steps here.

This is required even if you have already tested the app locally. If you
exported the site to a DevPanel template, verify that template instead of
creating another one.

1. Sign in to the [DevPanel console](https://console.devpanel.com/).
2. Set up the template in DevPanel, or review the template created by export.
3. Verify that the template is ready to launch an app.

## Create the Drupal Forge template page

> **TODO:** Add the detailed steps for creating and publishing the Drupal Forge
> template page here.

1. Sign in to [Drupal Forge](https://www.drupalforge.org/).
2. Create the template page.
3. Publish the template page.
4. Test launching an app from the page.

## Get help

Ask in [#drupalforge](https://drupal.slack.com/archives/C077WUMH7P1) on Drupal
Slack. See the
[organization profile](https://github.com/drupalforge/.github/blob/main/profile/README.md)
for vendor and contribution information.
