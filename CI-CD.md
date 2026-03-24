# Database

The [Deploy Database Schema](https://github.com/nheyek/heirloom.shop/actions/workflows/db-migrate.yml) does the following:
1. Authenticates with Digital Ocean using the access token repository secret
2. Adds the GitHub Actions runner IP to the database server firewall rules
3. Runs `dbmate up` to apply schema migrations
4. Runs `./seed_data.sh` to apply seed data changes
5. Removes the GitHub Actions runner IP to the database server firewall rules

# Application

The [Full App Deploy](https://github.com/nheyek/heirloom.shop/actions/workflows/app-deploy.yml) does the following:
1. Authenticates with Digital Ocean using the access token repository secret
2. Builds the Docker image (from `Dockerfile` in the top-level directory) with the latest code and repository secrets for API keys, etc.
3. Pushes the Docker image to the DigitalOcean registry with the "latest" tag
4. Triggers an application re-deploy with that image

**Note** If the image builds successfully but the container fails to start, the deployment will be automatically rolled back. This will not show up as a failed workflow run, so make sure to confirm the deployment succeeded in the DigitalOcean dashboard.
