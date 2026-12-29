---
name: omron-github-actions-federation
description: Lets GitHub Actions of OMRON repositories deploy into one AWS account without stored keys. It makes the OIDC provider, a read-only plan role and a deploy role per repository, the permission boundaries, and the GitHub Environments with their reviewers. Use it when a repository must be able to deploy to an account, when it needs another AWS service, stage or workspace, when a pipeline gets "Not authorized to perform sts:AssumeRoleWithWebIdentity" or AccessDenied, or when reviewing such a change. Most repositories are added to an existing call of this module, not with a new one.
license: MIT
---

# Using the GitHub Actions federation module

One call of this module covers **one AWS account**, for all repositories that deploy
there. So first look whether the account already has one:

- **It has:** add your repository to `github_oidc_consumers` there. That's the usual case.
  Go to [Add a repository](#add-a-repository).
- **It hasn't:** see [A new account](#a-new-account).

For OMRON's shared accounts the call is in `shared-workload`, and for the Connect One
accounts in `connect-one-workload`. In both, the repositories are in
`infrastructure/consumers.auto.tfvars`.

Never call the module in the repository that wants to deploy. The account can have only
one OIDC provider for GitHub, and such a repository would manage its own rights.

## Add a repository

```hcl
github_oidc_consumers = {
  cicd = { # the account
    "orders-service" = {
      services   = ["lambda", "logs", "dynamodb"]
      workspaces = ["test", "production"]

      environments = {
        test       = { requires_approval = false }
        production = {}
      }
    }
  }
}
```

After the apply, the repository has:

| In GitHub | For |
|---|---|
| `vars.CICD_READ_ROLE_ARN`, for the whole repository. The name follows the account's key. | The plan in a pull request |
| `vars.DEPLOY_ROLE_ARN`, in each GitHub Environment | The deploy, in a job with `environment: test` |
| `vars.TF_STATE_*` | The Terraform state |

A deploy job needs `permissions: id-token: write` and `contents: read`, and must run on
`main`: the Environments allow no other branch or tag.

### What a repository can set

| Field | What it does |
|---|---|
| `services` (required) | AWS prefixes such as `lambda`. The deploy role may do **everything** in them, on every resource in the account. Not `iam`, `sts`, `organizations` or `account`. |
| `environment` | The one GitHub Environment. By default the account's key. |
| `environments` | Instead of `environment`: several, each with its own deploy role. |
| `requires_approval` | `true` by default. With `environments`, set it per Environment. |
| `denied_resources` | Per Environment: ARNs that its deploy role may not touch, such as production's. It stops mistakes, not somebody who wants to get around it. |
| `workspaces` | Terraform workspaces, except `default`. Each one's empty state is created here. |
| `reviewer_team` | Another team than the default for approvals. The slug, not the name. |
| `plan_parameter_paths` | SSM parameters whose value a plan may read: `/orders/*`. Not for paths with secrets, see below. |
| `plan_object_buckets` | Buckets whose objects a plan may read. |
| `manages_github` | Only for a repository whose Terraform manages GitHub itself. Its plans can read the key of the GitHub App for plans. |
| `manages_account_baseline` | Exactly one repository per account: the one with this module in it. |

**A plan runs for every pull request, before anybody has reviewed it.** So whoever can push
a branch can read everything that the plan role can read. It can't read values from
Secrets Manager, except that one App key with `manages_github`. It can read every
parameter and object that you declare here, also a `SecureString`.

### Roles that the repository creates

The deploy role can create IAM roles only at `/services/<repository>/`, and only with the
`service` boundary:

```hcl
resource "aws_iam_role" "this" {
  name                 = "orders"
  path                 = "/services/orders-service/"
  permissions_boundary = var.service_boundary_arn
  assume_role_policy   = data.aws_iam_policy_document.trust.json
}
```

The boundary's ARN is in this module's output `permission_boundary_arns["service"]`.

## A new account

```hcl
module "github_actions_federation" {
  source  = "registry.connectstudios.com/omron/github-actions-federation/aws"
  version = "~> 3.1.2"

  account_key   = "cicd"
  account_id    = data.aws_caller_identity.current.account_id
  label_context = module.label.context

  github_oidc_consumers = {
    cicd = {
      "account-baseline" = { manages_account_baseline = true, services = [] } # this repository
      "orders-service"   = { services = ["lambda", "logs"] }
    }
  }

  repository_settings_owner        = "cicd"
  github_environment_reviewer_team = "cloud-foundations-in-connect-one-app"
  permission_boundaries            = var.permission_boundaries

  state_role_arn                 = var.state_role_arn
  read_state_role_arn            = var.read_state_role_arn
  state_bucket                   = var.state_bucket
  state_region                   = var.state_region
  workspace_provisioner_role_arn = var.workspace_provisioner_role_arn
}
```

- `module.label` is OMRON's label module, `omron/label/null`, with a `namespace` and
  **without** a stage. The input is called `label_context`, not `context`.
- `permission_boundaries` must have the classes `deploy`, `read`, `service` and `users`.
  They come from `aws-organization`'s output `shared_permission_boundaries`.
- The `state_…` and `workspace_…` values come from `shared-cicd-infrastructure`'s
  outputs. Without them the roles work, but have no Terraform state.
- The `github` provider needs the organization as `owner`, and a token that can manage
  the repositories. The `aws` provider must already be in the account: set
  `allowed_account_ids`.
- An account admin does the first apply, because the roles that a pipeline would use
  don't exist yet.

It needs Terraform 1.12, version 6.30 of the AWS provider and version 6.13 of the GitHub
provider, or later within the same major version.

More than one workspace for one account, or an account that another repository owns, such
as the management account? Read
[references/shared-accounts.md](references/shared-accounts.md) first.

### Other inputs

| Input | What it does |
|---|---|
| `account_ownership`, `stage` | See the reference above. |
| `repository_settings_owner` | The account key whose workspace manages what a repository has only once, such as its tag rules. |
| `github_app_key_arns` | The keys for repositories with `manages_github`. |
| `github_organization` | `OmronHealthCare-OHI` by default. |
| `github_environment_reviewer_team_permission` | The reviewer team's access to every repository. `maintain` by default. |
| `cicd_roles_path`, `github_oidc_path` | The roles' path, `/cicd/gha/` by default. |
| `create_workspace_states` | Only for tests. Leave it `true`. |

Outputs: `read_role_arn`, `deploy_role_arn`, `permission_boundary_arns`, `workspaces`,
`github_oidc_provider_arn`, `github_actions_settings` (everything a repository gets in
GitHub) and `github_app_installation_repositories`.

## When something fails

| What you see | Look at |
|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` on a deploy | The job has no `environment:`, or another one than the role trusts. |
| The same on a plan | The repository isn't in `github_oidc_consumers` for this account. |
| The login finds no credentials, or no `ACTIONS_ID_TOKEN_REQUEST_URL` | The job misses `permissions: id-token: write`. |
| `AccessDenied` on a service | It isn't in `services`. |
| `AccessDenied` on `iam:CreateRole` | The path or the boundary is missing on the role. |
| `AccessDenied` in a plan on a parameter or an object | Declare it in `plan_parameter_paths` or `plan_object_buckets`, unless it holds a secret. |
| `AccessDenied` in a plan on `secretsmanager:GetSecretValue` | That's on purpose. Let the plan use the secret's ARN, not its value. |
| The classes "don't cover every consumer's service" | Add the service in `aws-organization` first, and release that. |
| GitHub answered 404 for a repository's OIDC subject | The repository doesn't exist, or the GitHub App isn't installed on it. |
| `workspace select` fails in the first plan | The workspace isn't in `workspaces`, or that apply hasn't run yet. |
| An Environment "allows more than the main branch", or misses its reviewers | Somebody changed it by hand. Put it back in GitHub: an apply doesn't. |

## Mistakes to look for in a review

1. **A service that the repository doesn't need.** Each one is `<service>:*` on the whole
   account.
2. **`requires_approval = false` for production.** Then whoever can merge can deploy.
3. **A path or bucket with secrets in `plan_parameter_paths` or `plan_object_buckets`.**
   Every pull request can then read them.
4. **Stages in one account, treated as separated.** Their deploy roles have the same
   rights. Real separation takes an account per stage.
5. **A repository or an Environment that gets another name.** Its Environments, and the
   roles named after it, are replaced. Pipelines fail until they use the new ones.
6. **An account key that gets another name.** That also changes the name of
   `<ACCOUNT>_READ_ROLE_ARN` in every repository.
7. **A workspace or repository that is removed.** The state stays: delete it separately.
8. **`environment` and `environments` together,** or `requires_approval` next to
   `environments`. Both fail at plan.
