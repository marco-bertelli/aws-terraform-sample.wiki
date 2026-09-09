# Build it: from a local container to AWS

> [!WARNING]
> The live steps in this guide create billable AWS resources. Use your own accounts and DNS configuration, begin in development, and retire hourly resources when you finish the lab.

> [!NOTE]
> Prices and architecture rationale are covered in the companion article. This page focuses on building, inspecting, testing, recovering, and retiring the implementation.

## Contents

- [Run the actual application first](#run-the-actual-application-first)
- [Establish the account and DNS prerequisites](#establish-the-account-and-dns-prerequisites)
- [Bootstrap state without mixing accounts](#bootstrap-state-without-mixing-accounts)
- [Create the audit destination, then the environment](#create-the-audit-destination-then-the-environment)
- [Publish the image under the right identity](#publish-the-image-under-the-right-identity)
- [Activate and inspect the service](#activate-and-inspect-the-service)
- [Add the database only if you want its lab](#add-the-database-only-if-you-want-its-lab)
- [Make it fail while you are watching](#make-it-fail-while-you-are-watching)
- [Test the notification, then the condition](#test-the-notification-then-the-condition)
- [Check the evidence outside the workload account](#check-the-evidence-outside-the-workload-account)
- [Recovery means a usable result](#recovery-means-a-usable-result)
- [Finish the lab on the billing page](#finish-the-lab-on-the-billing-page)

All shell commands below run from the [shared GitHub repository](https://github.com/marco-bertelli/aws-terraform-sample), the one containing `app/`, `bootstrap/`, `audit/` and `platform/`. You can export that directory into its own repository. It uses the official AWS provider and has no dependency on private modules in a parent project.

Use Terraform 1.16.x, Python 3.10 or newer, Bash, AWS CLI v2 and Docker. The supplied container uses Node 24; you do not need to install Node locally to follow the Docker path. Initial provider and image downloads need network access.

The live steps require your own accounts and DNS configuration. They create billable resources. Begin in development, where the example selects one task. Local tests do not contact AWS, and this article does not present the live steps as already executed results.

## Run the actual application first

The server uses Node’s standard HTTP module. `GET /hello` returns the greeting, `GET /health` returns a small health response, unknown paths return 404 and unsupported methods return 405. There are no package dependencies or business data.

Build it, then run the supplied checks under the runtime restrictions:

```

bash scripts/check.sh
docker build --platform linux/amd64 -t course-hello:local app
docker run --rm --network none --read-only --cap-drop ALL --user 10001:10001 \
 --mount "type=bind,src=$PWD/app/server.test.js,dst=/app/server.test.js,readonly" \
course-hello:local node --test server.test.js
```

The Terraform tests use a mocked provider. The container tests use loopback within the isolated container. They check the HTTP contract, run the actual startup health command and verify a clean SIGTERM exit. A successful run gives us a useful artifact to take to AWS. It does not prove DNS, endpoint connectivity or an IAM permission in an account.

To try the API yourself, start the container in one terminal:

```
docker run --rm --read-only --cap-drop ALL --user 10001:10001 \
-p 127.0.0.1:8080:8080 course-hello:local
```
From another terminal:
```bash
curl --fail --show-error http://127.0.0.1:8080/hello
curl --fail --show-error http://127.0.0.1:8080/health
curl --include http://127.0.0.1:8080/missing
curl --include --request POST http://127.0.0.1:8080/hello
```
Expect 200, 200, 404 and 405. The host binding is deliberately local. This run has not made your laptop an internet-facing service.

## Establish the account and DNS prerequisites

The reference layout separates production from non-production and places audit storage in another account. Development and staging can initially share non-production, while keeping different VPCs and state keys. Their common account administrators remain a shared boundary.

Use your organization’s account setup and federated identities. This Terraform does not create an AWS organization, protect root accounts or assign human permission sets.

Prepare a publicly delegated Route 53 zone in the workload account. If you use a delegated development subdomain, supply that child zone’s ID. ACM validation needs working public DNS delegation; an invented zone ID cannot get the certificate issued.

Select the non-production session and check it:

```
export AWS_PROFILE=YOUR_NONPRODUCTION_PROVISIONER_PROFILE
export AWS_REGION=eu-west-2
export AWS_DEFAULT_OUTPUT=json
aws sso login --profile "$AWS_PROFILE"
aws sts get-caller-identity
```

The provisioner needs to create the platform resources and pass the reviewed service roles. Treat it as administration. Do not use the narrow image publisher for bootstrap: it intentionally lacks the required authority.

Before any plan, replace every example account ID, bucket name, hostname and email address in the copied configuration. Confirm two available AZs and the necessary account quotas. For a fresh run, use the default `helloaws` project name consistently so the expected trail names and configuration agree.

## Bootstrap state without mixing accounts

Terraform needs somewhere to retain its resource mapping before we can safely reuse it across environments. The bootstrap creates that storage with local state initially, then we migrate its state into the bucket it created.

Use a separate directory per account:

```
umask 077
mkdir -p config .work/bootstrap-nonprod
cp bootstrap/*.tf bootstrap/.terraform.lock.hcl .work/bootstrap-nonprod/
cp examples/bootstrap.tfvars.example config/nonprod.bootstrap.tfvars
```

Edit `config/nonprod.bootstrap.tfvars` with your non-production account, Region and globally unique state bucket name. Then inspect the proposed bootstrap:

```
terraform -chdir=.work/bootstrap-nonprod init
terraform -chdir=.work/bootstrap-nonprod plan \
-var-file=../../config/nonprod.bootstrap.tfvars -out=bootstrap.tfplan
terraform -chdir=.work/bootstrap-nonprod show bootstrap.tfplan
terraform -chdir=.work/bootstrap-nonprod apply bootstrap.tfplan
```

The apply command uses the saved plan you inspected. If it targets a different account or contains an unexpected replacement, resolve that before applying.

Generate configuration for the platform backend and the bootstrap’s own backend:

```
python3 scripts/write_backend.py .work/bootstrap-nonprod \
dev/platform.tfstate config/dev.backend.hcl
python3 scripts/write_backend.py .work/bootstrap-nonprod \
stage/platform.tfstate config/stage.backend.hcl
python3 scripts/write_backend.py .work/bootstrap-nonprod \
bootstrap/terraform.tfstate config/nonprod.bootstrap.backend.hcl
```

The helper writes private files and refuses to overwrite an existing one. That is intentional: an existing backend configuration should be inspected rather than silently redirected.

Now add the backend declaration only to this copied bootstrap root:

```
cat > .work/bootstrap-nonprod/backend.tf <<'EOF_BACKEND'
terraform {
backend "s3" {}
}
EOF_BACKEND
terraform -chdir=.work/bootstrap-nonprod init -migrate-state \
-backend-config=../../config/nonprod.bootstrap.backend.hcl
```

Review Terraform’s migration prompt and confirm the intended source and destination. Verify remote state before retiring local recovery copies according to your retention policy.

Repeat the same bootstrap sequence for the audit account under its own profile and directory, such as `.work/bootstrap-audit`, with `config/audit.bootstrap.tfvars`. Generate `config/audit.backend.hcl` using the state key `audit/terraform.tfstate`, and a separate audit bootstrap backend file for its `bootstrap/terraform.tfstate` key. Migrate that bootstrap with its own paths.

Production follows the same pattern when you reach promotion. Do not change the AWS profile beneath an already initialized local bootstrap and hope its state belongs to the new account.

## Create the audit destination, then the environment

Copy the audit example:

```
cp examples/audit.tfvars.example config/audit.tfvars
```

Set the audit account and destination bucket. The allowed trail ARNs must name the future workload trails exactly, including Region, workload account and `PROJECT-ENVIRONMENT` name. The dev trail for the default project is `helloaws-dev`. You can construct that ARN before the trail exists.

Under the audit profile, initialize and review the destination:

```
export AWS_PROFILE=YOUR_AUDIT_PROVISIONER_PROFILE
aws sts get-caller-identity
terraform -chdir=audit init -backend-config=../config/audit.backend.hcl
terraform -chdir=audit plan -var-file=../config/audit.tfvars \
-out=../.work/audit.tfplan
terraform -chdir=audit show ../.work/audit.tfplan
terraform -chdir=audit apply ../.work/audit.tfplan
```

The destination permits writes from the named trails and retains the delivered records under the audit account’s ownership. Do not loosen the policy to every possible source just to avoid matching the ARN.

Return to non-production. Copy and edit the development configuration:

```
export AWS_PROFILE=YOUR_NONPRODUCTION_PROVISIONER_PROFILE
aws sts get-caller-identity
cp examples/dev.tfvars.example config/dev.tfvars
```

Use your actual account and production-account IDs, delegated zone, hostname, alarm address and audit bucket. Retain these initial settings:

```
deploy_application = false
enable_database_lab = false
desired_count = 1
```

Initialize the environment and inspect its full plan:

```
bash scripts/tf.sh dev init
bash scripts/tf.sh dev plan -out="$PWD/.work/dev/foundation.tfplan"
bash scripts/tf.sh dev show "$PWD/.work/dev/foundation.tfplan"
bash scripts/tf.sh dev apply "$PWD/.work/dev/foundation.tfplan"
```

The foundation creates the VPC, public entry point, private endpoints, registry, identities and operational resources. It does not start a task with an imaginary image. The HTTPS listener returns an intentional **503** until activation.

```
APP_URL=$(bash scripts/tf.sh dev output -raw application_url)
curl --include --max-time 10 "$APP_URL/hello"
bash scripts/tf.sh dev output -json private_network
```

Check the certificate and hostname as well as the expected 503. Inspect the public and private routes, security-group references and endpoint availability. Confirm the SNS email subscription with its owner and inspect CloudTrail delivery status.

This stage already costs money. An absent ECS service does not make the ALB or interface endpoints stop billing.


*The foundation exists before publication; the service starts only after selecting the reviewed digest.*

## Publish the image under the right identity

Now the ECR repository exists, so we have a destination for the tested artifact. Read its URL under the provisioner, which can access the Terraform backend:

```
mkdir -p .work/release
bash scripts/tf.sh dev output -json repositories > .work/release/repositories.json
API_REPOSITORY=$(python3 -c 'import json; print(json.load(open(".work/release/repositories.json"))["api"])')
cp examples/release-record.md .work/release/hello-v1.md
```

Select your publishing session. The supplied validation workflow does not have AWS credentials; publication needs an explicit identity integration.

For a local operator using a separately authorized publishing profile:

```
export AWS_PROFILE=YOUR_NONPRODUCTION_PUBLISHING_PROFILE
aws sts get-caller-identity
export RELEASE_TAG=hello-v1
aws ecr get-login-password --region "$AWS_REGION" | \
docker login --username AWS --password-stdin "${API_REPOSITORY%%/*}"
docker tag course-hello:local "$API_REPOSITORY:$RELEASE_TAG"
docker push "$API_REPOSITORY:$RELEASE_TAG"
API_DIGEST=$(aws ecr describe-images \
 --repository-name "${API_REPOSITORY#*/}" \
 --image-ids imageTag="$RELEASE_TAG" \
 --query 'imageDetails[0].imageDigest' --output text)
printf '%s@%s\n' "$API_REPOSITORY" "$API_DIGEST"
```

Use a fresh release tag; the repository makes tags immutable. The printed reference identifies the artifact you will deploy. Keep the source revision, base image digest, publication digest and review decisions in the release record.

Under a scan-review identity with the necessary permission:

```
export AWS_PROFILE=YOUR_NONPRODUCTION_SCAN_REVIEW_PROFILE
aws ecr describe-image-scan-findings \
 --repository-name "${API_REPOSITORY#*/}" \
 --image-id imageDigest="$API_DIGEST" > .work/release/image-scan.json
```

Inspect the scan status before interpreting the findings. Pending or unsupported scanning does not mean the image passed. Account-level enhanced scanning may require a different review path. The publisher role deliberately lacks scan-inspection authority, so changing profiles here is part of the example rather than an accidental omission.

The pinned Node base makes the artifact identifiable. It still needs maintenance. When a relevant base-image fix is available, review its new digest, rebuild and repeat the checks. Keeping the old digest forever is not an update strategy.

## Activate and inspect the service

In `config/dev.tfvars`, set `api_image` to the printed `REPOSITORY@sha256:DIGEST` reference. Then set:

```
deploy_application = true
application_readiness_confirmed = true
```

The readiness flag records a human decision after review. It does not run a security scanner or certify the application.

Switch back to provisioning and review the release:

```
export AWS_PROFILE=YOUR_NONPRODUCTION_PROVISIONER_PROFILE
aws sts get-caller-identity
bash scripts/tf.sh dev plan -out="$PWD/.work/dev/hello-v1.tfplan"
bash scripts/tf.sh dev show "$PWD/.work/dev/hello-v1.tfplan"
bash scripts/tf.sh dev apply "$PWD/.work/dev/hello-v1.tfplan"
```

The plan should register the API definition, create its service and add the hostname forwarding rule. Check the exact image reference, 256 CPU units, 512 MiB memory, private subnets and role assignments. A database replacement would have no place in this release.

Inspect the running service:

```
CLUSTER=$(bash scripts/tf.sh dev output -raw cluster_name)
APP_URL=$(bash scripts/tf.sh dev output -raw application_url)
aws ecs describe-services --cluster "$CLUSTER" --services api \
 --query 'services[].{Desired:desiredCount,Running:runningCount,Pending:pendingCount,Deployments:deployments,Events:events[:5]}'
aws ecs list-tasks --cluster "$CLUSTER" --service-name api
curl --fail --show-error --max-time 10 "$APP_URL/hello"
curl --fail --show-error --max-time 10 "$APP_URL/health"
```

Use a task ARN from that inspection:

```
export TASK_ARN=YOUR_RUNNING_API_TASK_ARN
aws ecs describe-tasks --cluster "$CLUSTER" --tasks "$TASK_ARN" \
 --query 'tasks[].{Definition:taskDefinitionArn,AZ:availabilityZone,Status:lastStatus,Health:healthStatus,Containers:containers[].{Image:image,Digest:imageDigest},Network:attachments}'
```

Check the task definition’s image against the release record, then inspect the ENI and security groups from the returned attachments. There should be no public task address. The resolved platform-manifest digest can differ from a registry index digest, so compare the corresponding artifact identities rather than assuming every digest field refers to the same object.

At this point, the greeting is evidence for DNS, public TLS, routing and an executing application. It does not identify the code revision by itself: both old and new versions could return the same JSON.

Before promoting to staging and production, preserve the tested artifact in each environment’s own repository and verify the destination reference. Use distinct backend configuration and account sessions. The production guard requires at least two tasks and resource protection. Inspect actual AZ placement after deployment, then repeat the operating checks under that configuration.

## Add the database only if you want its lab

You can proceed directly to the failure exercise with the API as it is. To explore RDS and credentials, enable the database in development:

```
enable_database_lab = true
db_multi_az = false
```

Review and apply a new plan through the same development wrapper. This introduces protected database and backup resources; deciding to remove them later involves retention and lifecycle protection.

Read the maintenance repository URL:

```
bash scripts/tf.sh dev output -json maintenance > .work/release/maintenance.json
MAINTENANCE_REPOSITORY=$(python3 -c 'import json; print(json.load(open(".work/release/maintenance.json"))["repository"])')
```

Use a specifically authorized database-image publisher for the next step. The ordinary API publisher cannot push this privileged repository. Build `maintenance/`, inspect its findings and publish a fresh tag using the same ECR login and digest workflow as above.

Set `maintenance_image` to that repository’s reviewed digest and apply a new plan under the provisioner. This registers two definitions; it executes neither. The initializer definition receives the managed secret. The probe definition receives its scoped database task role and no administrator secret.

Under an approved database operator with backend-read, task-launch and the necessary scoped PassRole permissions:

```
export AWS_PROFILE=YOUR_NONPRODUCTION_DATABASE_OPERATOR_PROFILE
export DEVELOPMENT_ACCOUNT_ID=YOUR_NONPRODUCTION_ACCOUNT_ID
python3 scripts/run_maintenance.py dev --region "$AWS_REGION" \
 --account-id "$DEVELOPMENT_ACCOUNT_ID" --mode initialize
python3 scripts/run_maintenance.py dev --region "$AWS_REGION" \
 --account-id "$DEVELOPMENT_ACCOUNT_ID" --mode probe
```

The helper checks the account, launches the selected private task and verifies a successful exit. The probe’s log should report a successful TLS connection, IAM login, checkpoint read and SQL write denial. If the write succeeds, the probe fails and rolls the transaction back. A waiter timeout calls for task inspection before retrying, because the remote execution may still be running.

The lab also includes a controlled RDS-managed password rotation. Verify metadata and fresh task execution; do not copy the secret into a terminal or a release record to demonstrate that rotation occurred.

## Make it fail while you are watching

A working URL is a good place to begin an operating exercise. It is a poor place to end one.

Return to the development provisioner and retain a private recovery record:

```
export AWS_PROFILE=YOUR_NONPRODUCTION_PROVISIONER_PROFILE
aws sts get-caller-identity
mkdir -p .work/recovery
cp examples/recovery-record.md .work/recovery/task-replacement.md
CLUSTER=$(bash scripts/tf.sh dev output -raw cluster_name)
APP_URL=$(bash scripts/tf.sh dev output -raw application_url)
```

Record the current task count, image digest and health. In another terminal, export the same `APP_URL` and start a bounded continuity check:

```
for attempt in $(seq 1 60); do
date -u +%Y-%m-%dT%H:%M:%SZ
curl --silent --show-error --max-time 3 \
 --output /dev/null --write-out '%{http_code}\n' "$APP_URL/hello" || true
sleep 2
done
```

This sends low-rate synthetic requests and keeps recording through failures. Save the output privately. It is not a load test, but it can reveal whether replacement interrupts an ordinary client.

In the operator terminal, choose one confirmed development task:

```
aws ecs list-tasks --cluster "$CLUSTER" --service-name api
export TASK_TO_STOP=YOUR_CONFIRMED_DEVELOPMENT_TASK_ARN
aws ecs stop-task --cluster "$CLUSTER" --task "$TASK_TO_STOP" \
 --reason 'Scheduled synthetic replacement exercise'
```

Observe the service events, replacement task, image digest and target health. How long until the desired count is restored? Which response codes did the client see? With one development task, a gap is entirely plausible. To examine redundant service behavior, first apply a reviewed development configuration with two tasks and repeat under that known setup.

That measurement is worth more than an unqualified claim of “zero downtime.” It tells you how this release and configuration behaved during a defined event.

Notice another consequence: stopping a task does not contain a compromised image. ECS can launch the same revision again to restore desired capacity. An incident response must address what the service is allowed to run, not just the currently running process.

## Test the notification, then the condition

A metric is a measurement over time. A log records an event. An alarm evaluates a rule and may notify someone. These mechanisms need different tests.

The baseline alarms cover denied AWS actions, ALB-generated 5xx, target-generated 5xx and unhealthy targets. They use five-minute periods and two evaluation periods. A short replacement may never satisfy the alarm threshold. Missing data is treated as non-breaching, so the configuration does not treat silence as an outage.

Inspect them:

```
aws cloudwatch describe-alarms --alarm-name-prefix "$CLUSTER-" \
 --query 'MetricAlarms[].{Name:AlarmName,State:StateValue,Actions:AlarmActions,Enabled:ActionsEnabled,Missing:TreatMissingData}'
```

For an agreed development notification test, select the unhealthy-target alarm while it is OK and actions are enabled:

```
aws cloudwatch set-alarm-state --alarm-name "$CLUSTER-unhealthy_api" \
 --state-value ALARM --state-reason 'Scheduled notification exercise'
```

Confirm the message reached the intended responder. This tests a forced alarm transition and its notification path. A separate observation of real metric history is needed to test threshold behavior. Normal evaluation resumes after the temporary state.

For a failed-release exercise, retain the healthy artifact and build a diagnostic image in a separate local directory with a deliberately failing health command. Confine it to development. Review its plan, observe the failed stabilization and eligible rollback, then restore the healthy digest in Terraform. Do not leave the failed image in configuration after ECS has recovered. A later apply should not be an invitation to deploy it again.

## Check the evidence outside the workload account

Retrieve the trail ARN and inspect its delivery state:

```
TRAIL_ARN=$(bash scripts/tf.sh dev output -raw trail_arn)
aws cloudtrail get-trail-status --name "$TRAIL_ARN"
```

Find the supported administrative events associated with the exercise. Check logging status and delivery errors, rather than treating the existence of a trail resource as sufficient.

Under an audit-read identity, validate a bounded window of delivered records:

```
export AUDIT_PROFILE=YOUR_AUDIT_READ_PROFILE
export AUDIT_BUCKET=YOUR_AUDIT_BUCKET
export WINDOW_START=YOUR_UTC_START_TIME
export WINDOW_END=YOUR_UTC_END_TIME
aws --profile "$AUDIT_PROFILE" cloudtrail validate-logs \
 --trail-arn "$TRAIL_ARN" --s3-bucket "$AUDIT_BUCKET" \
 --region "$AWS_REGION" \
 --start-time "$WINDOW_START" --end-time "$WINDOW_END"
```

The audit identity needs the corresponding bucket read/list/location and public-key retrieval permissions. The baseline has no custom S3 prefix; the service-generated `AWSLogs` path is not a custom prefix to add here. Inspect record counts and gaps, including an empty window. Validation checks delivered-record integrity, not a guarantee that future events will continue to arrive.

## Recovery means a usable result

The stateless API needs a retained healthy image, configuration, state access, DNS and authorized deployment identities. Its code rollback has no database migration to undo.

A database restore introduces different work. **RTO**, the recovery time objective, concerns the time allowed to regain the defined service. **RPO**, the recovery point objective, concerns acceptable loss of recoverable state. For the optional lab, choose a recovery timestamp after the synthetic checkpoint was written and restore into an isolated target.

RDS point-in-time recovery creates a new instance. Its new endpoint and database resource ID must be reflected in the verification task and IAM login permission. The ordinary maintenance helper still targets the original instance; running it successfully does not verify the restore.

The **06-prove-it-and-recover.md** includes the restore command, the target-specific probe requirements and the evidence to retain. Those additional restore resources are a reviewed extension outside the original Terraform resource mapping. They also have a cost and a cleanup owner.


*Measure until the intended operation succeeds. “AWS accepted the restore request” is the start of recovery, not its completion.*

These exercises expose what the platform has actually bought you: a known replacement mechanism, a release identity you can inspect, notification paths you can test and records with an independent owner. The results will also expose what still needs work.

## Finish the lab on the billing page

When you have finished, run the cost model again with the resources and lifetime you actually used:

```
python3 costs/estimate.py --profile lab
python3 costs/estimate.py --profile always-on
python3 costs/estimate.py --profile ha
python3 costs/estimate.py --profile ha --database multi
```

Compare the assumptions with account usage. Did the foundation remain active for 48 hours or ten days? Were there extra restore instances? Did a verbose log stream make the allowance unrealistic? Were account-level state costs counted twice?

Tagging resources helps with ownership, but cost-allocation tags also need activation in the billing workflow. The workload, bootstrap and shared audit resources may use different tag values or allocation conventions; check them rather than filtering only for the API’s project name. Create a budget with actual and forecast notifications and assign a responder. Treat it as detection, not an immediate spending ceiling.

Setting `deploy_application = false` removes the running service and saves its task-hours. Most of the fixed foundation remains. The 48-hour estimate only makes sense if the hourly resources are actually retired after 48 hours.

For a database-disabled development environment, start by reviewing a destruction plan:

```
bash scripts/tf.sh dev plan -destroy -out="$PWD/.work/dev/retire.tfplan"
bash scripts/tf.sh dev show "$PWD/.work/dev/retire.tfplan"
```

Review the inventory and decide what must survive before applying a refreshed, authorized retirement plan. The nonempty image repository and access-log bucket deliberately resist casual deletion. State and audit storage live in different roots and should not disappear as an accidental side effect of ending the API exercise.

If you enabled the database, its lifecycle guards, final snapshot and backup retention require an additional retirement decision. `protect_resources = false` does not remove hard `prevent_destroy` protections. A stopped RDS instance also retains storage costs and is subject to service rules about restarting; stopping it is not permanent retirement.

The remaining snapshots, images, keys, logs, zones and retained audit versions need an owner and a retention date. Confirm what remains in AWS, then inspect the subsequent billing data. Closing a terminal is not a cleanup procedure.