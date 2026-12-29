# Several workspaces in one account, or an account that isn't yours

The OIDC provider and the boundary policies exist once per account.
`account_ownership` says who makes them:

| Value | Use it when |
|---|---|
| `owner` (default) | This workspace is the only one for the account, or the first of several. |
| `sibling` | Another workspace of the same configuration is the owner. |
| `guest` | Another repository owns the account. OMRON's management account is one: `aws-organization` owns it. |

## Several stages in one account

Exactly one workspace is the owner. All of them set `stage`, also the owner:

```hcl
module "github_actions_federation" {
  source  = "registry.connectstudios.com/omron/github-actions-federation/aws"
  version = "~> 3.1.2"

  account_key       = "${var.stage}-eu"
  account_id        = data.aws_caller_identity.current.account_id
  label_context     = module.label.context # without a stage
  stage             = var.stage
  account_ownership = var.stage == "dev" ? "owner" : "sibling"

  github_oidc_consumers = {
    for key in ["dev-eu", "qa-eu"] : key => {
      "account-baseline" = { manages_account_baseline = true, services = [] }
      "orders-service"   = { services = ["lambda", "logs"] }
    }
  }

  repository_settings_owner        = "dev-eu"
  github_environment_reviewer_team = "cloud-foundations-in-connect-one-app"
  permission_boundaries            = var.permission_boundaries
}
```

- **Apply the owner first,** the first time and after every change to the boundaries. Until
  then, the siblings' plans fail and say so.
- **Pass the same values in every workspace,** except `account_key`, `stage`,
  `account_ownership` and the other repositories. The baseline repository's boundary is
  made from them, and a difference fails the plan.
- **The role names get the stage:** `orders-service-dev-deploy`. Setting `stage` later
  replaces all roles.
- **One region per stage and account.** Two regions of one stage in one account would
  claim the same role names.
- **No other repository's name may start with the baseline repository's name and a `-`.**

With an account per stage you need none of this. Leave `stage` out.

## A region per stage

The module takes no region, because IAM has none. Use a workspace per stage and region,
with a key such as `dev-eu`. A repository then finds its plan role in
`vars.DEV_EU_READ_ROLE_ARN`, and its Environment is called `dev-eu`.

Add a new region here first, and only then to the repository's own list of regions.
Remove one the other way round.

## As a guest

- The roles come at `/cicd/gha/<baseline repository>/`.
- **An account admin applies every change to IAM, from their own machine, before the
  pipeline runs.** Otherwise the deploy stops with `AccessDenied`. This includes a new
  repository, a new service, and a new version of this module that changes a role.
- The pipeline does apply the rest: Environments, variables and workspaces.
- Give the baseline repository no `services`.
- There can be no siblings.
