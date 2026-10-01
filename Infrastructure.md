Heirloom is hosted on [DigitalOcean](https://cloud.digitalocean.com/projects/1cfbe3ed-3429-4437-b6a3-a3a966650c20) and provisioned with Terraform. State and all variables (including secrets) live in [HCP Terraform](https://app.terraform.io) — organization `Heirloom`, one workspace per environment (currently just `heirloom-dev`). Nothing is stored or sourced locally anymore; this is deliberate, since a local secret value accidentally getting applied to a deployed environment is exactly what used to go wrong.

## Prerequisites
* [Install Terraform](https://developer.hashicorp.com/terraform/install)
* [Install doctl](https://docs.digitalocean.com/reference/doctl/how-to/install) (for manual ops like CDN flushes — unrelated to Terraform itself now)
* Get added to the `Heirloom` organization in HCP Terraform
* Authenticate the Terraform CLI against HCP Terraform — either run `terraform login` (opens a browser, stores a personal token in `~/.terraform.d/credentials.tfrc.json`), or set the `TF_TOKEN_app_terraform_io` environment variable to a personal API token (Account Settings → Tokens in HCP Terraform)
* Add SSH key to DigitalOcean
```
doctl auth init
doctl compute ssh-key create "my-key" --public-key "$(cat ~/.ssh/id_rsa.pub)"
```

You do **not** need a `DIGITALOCEAN_TOKEN`, Stripe/Resend keys, or Spaces credentials in your own shell or a local `.tfvars` file for any of this — every variable Terraform needs is a workspace variable in HCP Terraform (see below), and `apply`/`plan` execute remotely on HCP Terraform's own runners using those, not your local environment.

## Workspace variables
Each environment's HCP Terraform workspace holds two categories of variables:

**Terraform variables** (map 1:1 to `variable` blocks in `infrastructure/variables.tf`):
* `environment`, `region`, `droplet_size`, `db_size`, `domain_prefix`, `cdn_custom_domain` — plain strings
* `trusted_ips`, `cors_allowed_origins` — lists, so the "HCL" toggle must be on when setting them
* `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `RESEND_API_KEY`, `DO_SPACES_KEY`, `DO_SPACES_SECRET` — marked Sensitive, passed through to the deployed app as runtime env vars

**Environment variables** (consumed by the `digitalocean` provider itself, not by our `.tf` config — these authenticate Terraform's own API calls, separate from the app's runtime secrets above):
* `DIGITALOCEAN_TOKEN` — the provider's main DO API token
* `SPACES_ACCESS_KEY_ID` / `SPACES_SECRET_ACCESS_KEY` — same values as `DO_SPACES_KEY`/`DO_SPACES_SECRET` above, just under the names the provider expects for Spaces API calls (bucket policy, CORS config, etc.)

To rotate any of these, edit the value directly in the workspace's Variables tab — there's no code change or redeploy needed on its own, just run `apply` afterward to push the change.

## Provisioning
From the `infrastructure` directory:

```
terraform init
```

This connects to the `heirloom-dev` workspace (pinned by name in the `cloud` block in `main.tf`) rather than using local state.

### New Environments
`main.tf`'s `cloud` block currently points at exactly one workspace by name, so standing up a new environment means: create a new workspace in HCP Terraform (e.g. `heirloom-prod`), populate it with the same set of variables as above (with that environment's own values), point the `cloud` block at it, then run:
```
./bootstrap.sh [environment]
```
There are circular dependencies on first creation that this handles by applying a few resources at a time. It will prompt you to run the [Build & Deploy Docker Image](https://github.com/nheyek/heirloom.shop/actions/workflows/docker-image-deploy.yml) GitHub Actions workflow between steps — the App Platform deploy step fails if a working Docker image isn't in the registry yet.

Once the resources are all created, the server app must be given database access by running the [Grant App DB Access](https://github.com/nheyek/heirloom.shop/actions/workflows/grant-app-db-access.yml) GitHub Actions workflow.

### Ongoing Development
Regular changes can be applied with:
```
terraform plan
terraform apply
```
No flags needed — the workspace supplies every variable. `plan` prints a link to the run on HCP Terraform; open it to see the full diff (the terminal collapses unchanged and sensitive-containing blocks, which can look identical at a glance — the run page doesn't).

Test changes to the Dockerfile:
```
doctl registry login
docker pull registry.digitalocean.com/heirloom-shop/node-app:latest
docker run -it --rm registry.digitalocean.com/heirloom-shop/node-app:latest sh
```
