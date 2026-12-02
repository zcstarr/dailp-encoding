# Staging backend runbook

Use this runbook for the Terraform/ECS staging backend. It does not deploy the website or change the legacy Nix/Lambda stack. Run the commands from the repo root in the same Bash session with Terraform 1.10+, AWS CLI, `jq`, Docker Buildx, and `dig` for the DNS check. Run one release at a time and stop if any step fails.

- **New environment:** prepare state, foundation, and public DNS; publish with `--include-bootstrap`; run `db-bootstrap` and then `db-migrate` before deploying GraphQL.
- **Routine release:** initialize against the existing state if needed; publish without `--include-bootstrap`; run only `db-migrate`; deploy GraphQL and gate success on the smoke test. Do not reapply foundation or DNS unless their configuration changed.

## 1. Prepare AWS and Terraform state

Authenticate with the approved staging AWS profile. Export `AWS_PROFILE` and `TF_VAR_account_id`, using the independently known staging account ID. Stop if this check fails:

```bash
test "$(aws sts get-caller-identity --query Account --output text)" = "${TF_VAR_account_id:?Set the expected staging account ID}"
```

If the approved state bucket does not exist yet, set `TF_VAR_state_bucket_name` and run `init`, `plan`, and a reviewed `apply` in [`infra/terraform/bootstrap`](../terraform/bootstrap). It uses local state; keep that state secure. Read the new bucket name with `terraform -chdir=infra/terraform/bootstrap output -raw state_bucket_name`.

[The staging release config](staging-release-config.json) defines the S3 bucket, region, and `state_keys` for both manual init and CI. The map lists every staging root; the release IAM policies separately control which state files CI can access. Check that the config points to the approved staging bucket and the existing keys. The roots share the bucket, not the state. Changing a value here does not migrate state. The release config also defines the API hostname shared by the app and release IAM; `staging.tfvars` sets app sizing.

From the repo root, initialize all four routine release roots or pass only the ones you need:

```bash
bash infra/release/init-staging.sh foundation dns db_jobs app
```

If an existing checkout reports a backend configuration change, verify the bucket and keys match the ones already in use. Then rerun the helper with `TF_CLI_ARGS_init=-reconfigure` to refresh the local backend settings. Do not use `-migrate-state` for this change.

### First-time infrastructure only (or intentional changes)

Plan and apply foundation before publishing images, and DNS before deploying GraphQL. Use `apply` with the same arguments as `plan` and review the changes at the prompt:

```bash
terraform -chdir=infra/terraform/foundation plan -input=false -var-file=staging.tfvars
terraform -chdir=infra/terraform/dns plan -input=false -var=zone_name=staging.captainslog.website
```

Foundation creates the private RDS instance and the app and migrator secret resources. A secret ARN does not mean it has a password yet; `db-bootstrap` initializes those passwords. RDS and NAT accrue charges while provisioned.

For a new DNS setup, point the domain registrar at the nameservers from `terraform -chdir=infra/terraform/dns output apex_name_servers` after preserving any existing public records. Terraform delegates `staging.captainslog.website` from that apex zone. Before applying the app, check that these agree (order does not matter):

```bash
dig +short NS staging.captainslog.website
terraform -chdir=infra/terraform/dns output name_servers
```

### One-time staging Cognito setup

An AWS admin manages the staging user pool, browser app client, and `Editors` and `Contributors` groups in the [Cognito root](../terraform/cognito/main.tf). It uses separate state that the routine release roles do not read. Use the staging admin profile and `TF_VAR_account_id` from above.

```bash
bash infra/release/init-staging.sh cognito
terraform -chdir=infra/terraform/cognito plan -input=false
```

On the first plan, expect four additions: the user pool, the browser app client, and the two groups. Review the plan before applying. Self-signup is disabled; manage individual test users outside Terraform and don't point the local emulator scripts at AWS.

### One-time IAM setup for GitHub Actions releases

The [Release staging backend workflow](../../.github/workflows/release-staging.yml) is for routine releases to an existing staging deployment. Skip this section if you release manually. An AWS admin manages the GitHub OIDC provider and roles in the [`release-iam` root](../terraform/release-iam/main.tf), using the existing bucket and the dedicated `state_keys.release_iam` key in `staging-release-config.json`. The workflow uses these roles; it does not create them.

1. Verify that `github_repository` in [the staging release config](staging-release-config.json) names the repository running the workflow (currently `zcstarr/dailp-encoding`). From the repo root, with `jq` installed and `gh` authenticated, look up the OIDC subject prefix GitHub reports for that repository:

   ```sh
   jq -er '.github_repository | "repos/\(.)/actions/oidc/customization/sub"' \
     infra/release/staging-release-config.json |
     xargs -I '{}' gh api '{}' --jq '.sub_claim_prefix'
   ```

   Confirm the output matches `github_oidc_subject_prefix` in the staging release config. Rerun the lookup if you switch repositories or change the repository's OIDC settings; don't assemble the prefix by hand. Terraform appends `:ref:refs/heads/main` for the plan role and `:environment:staging` for the deploy role, so don't include either suffix in the config.

   If the account already has a GitHub OIDC provider managed outside this root, reference it instead of creating a duplicate.
2. With the staging admin profile and `TF_VAR_account_id` set, initialize the IAM root and save a plan. Terraform looks up the existing **private** Route 53 zone by the configured API hostname and the VPC ID from foundation state. No hosted zone ID is needed from the operator. The foundation, DNS, and DB jobs state must already exist. If the private zone doesn't exist yet, deploy the app manually in section 4 first; the IAM plan will fail rather than grant broader DNS access.

   ```bash
   mkdir -p tmp
   bash infra/release/init-staging.sh release_iam
   terraform -chdir=infra/terraform/release-iam plan -input=false \
     -out="$PWD/tmp/release-iam.tfplan"
   ```

   Review the plan before applying. It should only change the release IAM resources, not the staging infrastructure or state bucket. Apply the reviewed plan and read the ARN outputs:

   ```bash
   terraform -chdir=infra/terraform/release-iam apply "$PWD/tmp/release-iam.tfplan"
   terraform -chdir=infra/terraform/release-iam output -raw plan_role_arn
   terraform -chdir=infra/terraform/release-iam output -raw deploy_role_arn
   ```

3. In the GitHub repository that runs the workflow, add the ARNs as follows:

   | Terraform output | GitHub secret | Where to add it |
   | --- | --- | --- |
   | `plan_role_arn` | `STAGING_PLAN_ROLE_ARN` | **Settings → Secrets and variables → Actions → Repository secrets** |
   | `deploy_role_arn` | `STAGING_DEPLOY_ROLE_ARN` | **Settings → Environments → staging → Environment secrets** |

   Under **Actions → Variables**, set `STAGING_ACCOUNT_ID`. CI reads the bucket from `staging-release-config.json`; `STAGING_STATE_BUCKET` is no longer used. Set `STAGING_CLIENT_CIDRS` if needed, as a JSON array. In the `staging` environment settings, restrict deployments to `main` and enable **Required reviewers**; without an approval rule, the deploy job can start automatically after planning succeeds.

**Hostname changes and zone replacement.** The app's DNS record, TLS certificate, smoke test, and IAM lookup all use `graphql.api_hostname` from [the staging release config](staging-release-config.json). This keeps the configured hostname consistent and avoids asking the operator for a zone ID, but it does not prevent changes to the live zone. IAM permissions are scoped to the zone ID, which changes if the zone is recreated, even under the same hostname. Treat a hostname change as an infrastructure change: once the replacement zone exists, review and apply a fresh `release-iam` plan before resuming routine CI releases. Otherwise the plan role can fail with `AccessDenied` when it reads the new zone.

The plan role can read release state, manage Terraform locks, push images to staging ECR, and upload plans. The deploy role can download plan bundles, write only the DB jobs and GraphQL state files, register routine task revisions, update the GraphQL ECS service, and run and inspect the migration and smoke tasks. Neither role can access release IAM state. **Apply both policies and configure the GitHub approval gate before dispatching the workflow.**

Review both saved plans before approving. Routine CI should only replace migration, GraphQL, and smoke task revisions and update the GraphQL service; the bootstrap task definition should be unchanged. Use the manual infrastructure process for DNS, networking, IAM, or bootstrap changes. AWS does not support family-level scoping for `ecs:DeregisterTaskDefinition`, so the deploy role's old-revision cleanup permission applies to any task definition in the staging region. Registration and task launches are scoped to their intended families; CI cannot run bootstrap.

## 2. Publish the release images

[`backend.sh`](backend.sh) publishes digest-pinned images to the foundation ECR repository. It does not run jobs or deploy the app. Keep generated manifests and plans under the gitignored `tmp/` directory; never commit state, state backups, or secret values.

**Routine release:**

```bash
mkdir -p tmp
manifest=tmp/images.json
jobs=(db-migrate)
bash infra/release/backend.sh > "$manifest"
```

**New database only, or explicit bootstrap recovery:** use this block instead. The extra image is for initializing database logins, not for routine schema changes.

```bash
mkdir -p tmp
manifest=tmp/images-with-bootstrap.json
jobs=(db-bootstrap db-migrate)
bash infra/release/backend.sh --include-bootstrap > "$manifest"
```

Continue only if the publisher succeeds. Use the same manifest for the migration, GraphQL server, and smoke image in this release.

## 3. Register and run the database jobs

The `db-jobs` root registers both tasks, so it needs a bootstrap digest even on a routine release. When the manifest omits it, reuse the image from the currently registered bootstrap revision. This does not run `db-bootstrap`. Keep the deployed name `dailp-staging-db-jb`; overriding it can replace resources. The jobs security group already has access to private RDS on TCP `5432`.

```bash
(
  set -euo pipefail
  unset TF_VAR_name
  TF_VAR_foundation="$(terraform -chdir=infra/terraform/foundation output -json foundation)"
  migration_image="$(jq -er '.migration_image' "$manifest")"
  bootstrap_image="$(jq -r '.bootstrap_image // ""' "$manifest")"
  if [[ -z "$bootstrap_image" ]]; then
    bootstrap_task="$(terraform -chdir=infra/terraform/db-jobs output -json run |
      jq -er '.task_definitions["db-bootstrap"]')"
    bootstrap_image="$(aws ecs describe-task-definition --region us-east-1 \
      --task-definition "$bootstrap_task" --output json |
      jq -er '.taskDefinition.containerDefinitions[] | select(.name == "db-bootstrap") | .image')"
  fi
  TF_VAR_job_images="$(jq -cn --arg bootstrap "$bootstrap_image" --arg migration "$migration_image" \
    '{bootstrap_image: $bootstrap, migration_image: $migration}')"
  export TF_VAR_foundation TF_VAR_job_images

  terraform -chdir=infra/terraform/db-jobs plan -input=false \
    -out="$PWD/tmp/db-jobs-staging.tfplan"
)
```

After reviewing the plan, apply it with `terraform -chdir=infra/terraform/db-jobs apply "$PWD/tmp/db-jobs-staging.tfplan"`. A saved plan applies without another confirmation prompt. Stop if the plan proposes unexpected replacements or deletions.

Apply registers the task revisions; it does not execute them. Run the jobs selected in step 2. The operator needs ECS run/describe permissions and permission to pass the configured roles. The jobs run in private subnets without public IPs.

```bash
(
  set -euo pipefail
  run="$(terraform -chdir=infra/terraform/db-jobs output -json run)"
  cluster="$(jq -er '.cluster' <<< "$run")"
  network="$(jq -ce '.network' <<< "$run")"

  for job in "${jobs[@]}"; do
    definition="$(jq -er --arg job "$job" '.task_definitions[$job]' <<< "$run")"
    task="$(aws ecs run-task --region us-east-1 --cluster "$cluster" \
      --launch-type FARGATE --platform-version 1.4.0 --task-definition "$definition" \
      --network-configuration "$network" --output json |
      jq -er 'if (.failures | length) > 0 then error(.failures | tostring)
              else .tasks[0].taskArn // error("ECS returned no task ARN") end')"
    printf 'Waiting for %s: %s\n' "$job" "$task"
    aws ecs wait tasks-stopped --region us-east-1 --cluster "$cluster" --tasks "$task"
    result="$(aws ecs describe-tasks --region us-east-1 --cluster "$cluster" \
      --tasks "$task" --output json)"
    jq '.tasks[0] | {stoppedReason, containers: [.containers[] | {name, exitCode, reason}]}' \
      <<< "$result"
    jq -e --arg job "$job" 'any(.tasks[0].containers[]?; .name == $job and .exitCode == 0)' \
      <<< "$result" >/dev/null
  done
)
```

**Continue only after `db-migrate` exits `0`** (and `db-bootstrap` exits `0` when run). If a task fails to start, check its ECS stopped reason. For a container failure, see CloudWatch log group `/ecs/dailp-staging-db-jb`, stream `<job>/<job>/<task-id>`.

## 4. Deploy GraphQL and run the smoke test

GraphQL needs the staging Cognito pool and browser app client IDs. Read `user_pool_id` and `user_pool_client_id` from `terraform -chdir=infra/terraform/cognito output` using the staging admin profile. For CI, set them as repository Actions variables `STAGING_COGNITO_USER_POOL_ID` and `STAGING_COGNITO_CLIENT_ID`. For a manual plan, set `TF_VAR_cognito_user_pool_id` and `TF_VAR_cognito_client_id` instead. The release roles do not read Cognito state.

Plan with the same release manifest. The app root uses the public DNS zone output for ACM validation and creates a private DNS alias for its internal ALB. Keep `STAGING_CLIENT_CIDRS` unset or `[]` unless approved clients already use CIDR-based access. The smoke task gets access through its own security group.

```bash
(
  set -euo pipefail
  TF_VAR_foundation="$(terraform -chdir=infra/terraform/foundation output -json foundation)"
  TF_VAR_public_dns_zone_id="$(terraform -chdir=infra/terraform/dns output -raw zone_id)"
  TF_VAR_image="$(jq -er '.graphql_image' "$manifest")"
  TF_VAR_smoke_image="$(jq -er '.smoke_image' "$manifest")"
  : "${TF_VAR_cognito_user_pool_id:?Set the staging Cognito user pool ID}"
  : "${TF_VAR_cognito_client_id:?Set the staging Cognito app client ID}"
  export TF_VAR_cognito_user_pool_id TF_VAR_cognito_client_id
  TF_VAR_staging="$(jq -cn --arg account "${TF_VAR_account_id:?Set the expected staging account ID}" \
    --argjson cidrs "${STAGING_CLIENT_CIDRS:-[]}" '{account_id: $account, client_cidrs: $cidrs}')"
  export TF_VAR_foundation TF_VAR_public_dns_zone_id TF_VAR_image TF_VAR_smoke_image TF_VAR_staging

  terraform -chdir=infra/terraform/environments/staging plan -input=false \
    -var-file=staging.tfvars -out="$PWD/tmp/graphql-staging.tfplan"
)
```

Review and apply the plan:

```bash
terraform -chdir=infra/terraform/environments/staging apply "$PWD/tmp/graphql-staging.tfplan"
```

Wait for ECS to stabilize, then run the smoke test from the repo root:

```bash
cluster="$(terraform -chdir=infra/terraform/environments/staging output -raw graphql_cluster_arn)" &&
  service="$(terraform -chdir=infra/terraform/environments/staging output -raw graphql_service_name)" &&
  aws ecs wait services-stable --region us-east-1 --cluster "$cluster" --services "$service" &&
  bash infra/release/run-graphql-smoke.sh
```

The [launcher](run-graphql-smoke.sh) starts a one-off Fargate task inside the VPC. Exit `0` proves the task resolved the private hostname, verified TLS, and ran a database-backed GraphQL query. An empty collections list is fine on an unseeded database. `/healthz` alone does not prove database access. If the smoke test fails, the release has not passed; check the stopped reason and `/ecs/dailp-staging-graphql-smoke` logs. You can rerun the launcher without rebuilding or applying Terraform.

Once the routine release works from a fresh checkout, automate the same sequence in CI. Keep database bootstrap out of routine CI releases.
