# Odoo.sh Deployment Guide

## Getting Started

This guide will walk you through deploying your Odoo ERP on Odoo.sh, the official cloud platform.

### 1. Create a Project

- Go to [Odoo.sh](https://www.odoo.sh) and sign in with your Odoo.com account.
- Click on "New Project" and choose your subscription plan.
- Select the Odoo version you want to use.
- Choose to host your repository on Odoo.sh or connect to an existing GitHub repository.

### 2. Understand Branches

Odoo.sh uses a branch-based workflow. The main branches are:

- **Production:** This is the live version of your application.
- **Staging:** This is a copy of the production environment used for testing.
- **Development:** These are branches used for developing new features.

### 3. Builds

Every commit to a branch triggers a new build. A build is a container with your Odoo instance running. You can access the database, logs, and a shell for each build.

### 4. Settings

The settings section allows you to manage your project's configuration, including:

- **Custom domains:** Set up your custom domain for your production database.
- **Collaborators:** Add team members to your project.
- **Submodules:** Add external repositories to your project.

### 5. Online Editor

Odoo.sh provides an online editor to make quick changes to your code directly from the browser.

## Connecting GitHub

If you chose to host your repository on GitHub, you need to connect your Odoo.sh project to it.

### 1. Authorize Odoo.sh

- In your project's settings, go to the "GitHub" tab.
- Click on "Authorize Odoo.sh" and follow the instructions to grant access to your GitHub account.

### 2. Select Your Repository

- Once authorized, you can select the repository you want to link to your project.
- You can also choose to create a new repository from your Odoo.sh project.

### 3. Webhooks

Odoo.sh will automatically add a webhook to your repository. This webhook will notify Odoo.sh of any new commits, which will trigger new builds.

## Deploying to Production

Once you are ready to go live, you can deploy your project to production.

### 1. Merge to Production

- The production branch is the only branch that can be deployed to the production server.
- To deploy your changes, merge your development branch into the staging branch first for testing.
- Once you have tested your changes in staging, merge the staging branch into the production branch.

### 2. The Production Build

- Once you merge to the production branch, a new build will be created.
- This build will be deployed to the production server.
- You can monitor the deployment process in the builds history.

### 3. Custom Domains

- If you have a custom domain, you can link it to your production database in the settings.
- You will need to configure your DNS records to point to the Odoo.sh servers.