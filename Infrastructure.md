Heirloom is hosted on [DigitalOcean](https://cloud.digitalocean.com/projects/1cfbe3ed-3429-4437-b6a3-a3a966650c20) and provisioned with Terraform.

## Prerequisites
* [Install Terraform](https://developer.hashicorp.com/terraform/install)
* [Install doctl](https://docs.digitalocean.com/reference/doctl/how-to/install)
* [Create a DigitalOcean access token](https://docs.digitalocean.com/reference/api/create-personal-access-token) and set the `DIGITALOCEAN_TOKEN` environment variable
* [Create a Spaces access key](https://cloud.digitalocean.com/account/api/spaces) and set the following environment variables:
  * `DO_SPACES_KEY` — the access key ID
  * `DO_SPACES_SECRET` — the secret access key
* Set the following secret environment variables for `./tf.sh` to forward to the app:
  * `STRIPE_SECRET_KEY`
  * `STRIPE_WEBHOOK_SECRET`
  * `RESEND_API_KEY`
* Add SSH key to DigitalOcean
```
doctl auth init
doctl compute ssh-key create "my-key" --public-key "$(cat ~/.ssh/id_rsa.pub)"
```

## Provisioning
First, navigate to the `infrastructure` directory.

When running for the first time, initialize Terraform:
```
terraform init
```

### New Environments
When creating new environments, there are circular dependencies that are handled by running the following:
```
./bootstrap.sh [environment]
```
This will prompt the user to run the [Build & Deploy Docker Image](https://github.com/nheyek/heirloom.shop/actions/workflows/docker-image-deploy.yml) GitHub Actions workflow between steps. The App Platform deploy step will fail if a working Docker image is not pushed to the registry beforehand.

Once the resources are all created, the server app must be given database access by running the [Grant App DB Access](https://github.com/nheyek/heirloom.shop/actions/workflows/grant-app-db-access.yml) GitHub Actions workflow.

### Ongoing Development
Regular changes can be applied with:
```
./tf.sh apply [environment]
```
Test changes to the Dockerfile:
```
doctl registry login
docker pull registry.digitalocean.com/heirloom-shop/node-app:latest
docker run -it --rm registry.digitalocean.com/heirloom-shop/node-app:latest sh
```