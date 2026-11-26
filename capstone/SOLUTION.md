# Capstone write-up — The Private, Keyless App Server

> My write-up of the Module 5 capstone. Fill this in as you complete each phase. Screenshots go in `screenshots/`, with the account ID, username, email and IP redacted.

## Read-through answers
1. **The missing route and what it means:** The route table has no `0.0.0.0/0` route at all: no internet gateway and no NAT gateway. The instance can't reach the internet, and nothing on the internet can reach it. Its only ways out are the VPC endpoints (to specific AWS services) and the `local` route. Removing the NAT further protects anything in the private subnet: with no path out, malware can't call home and data can't be sent to the internet. (Cost note: five interface endpoints cost about the same per hour as one NAT gateway, so the main win here is security, not price.)
2. **What enforces IMDSv2:** The launch template's `MetadataOptions` with `HttpTokens: required` (and `HttpPutResponseHopLimit: 1`). Every metadata request must first get a session token with a PUT, which blocks the IMDSv1-style SSRF credential theft from Linux 2.1. The HTTPS (443) rule in the template belongs to the endpoint security group and is unrelated: the metadata service is plain HTTP at 169.254.169.254 and never leaves the instance.
3. **Where the password is:** It's stored in AWS Secrets Manager, and it isn't in the template at all. `GenerateSecretString` tells AWS to create a random 24-character password at deploy time, so no person ever types or sees it, and it never lands in Git. The template only defines the username and the password rules. At runtime the app reads it with its role (`secretsmanager:GetSecretValue` on that one secret).

## Phase 1 — Deploy
Deployed stack `cap5` from `capstone.yaml` (83 events). Timeline:
- 17:43:29 — stack creation started
- 17:48:17 — `AppInstance`: **Received SUCCESS signal** from the instance, then CREATE_COMPLETE
- 17:49:20 — stack **CREATE_COMPLETE** (about 6 minutes)

The `CreationPolicy` made CloudFormation hold `AppInstance` in CREATE_IN_PROGRESS until the instance's user data ran `cfn-signal`. So "complete" means the server actually finished setting itself up, not just that EC2 launched it. The signal reached CloudFormation through the `cloudformation` VPC endpoint, because the subnet has no internet route.

**Evidence**:

**Stack create complete**

![Stack create complete](screenshots/01-stack-create-complete.png)

**Success signal**

![Success signal](screenshots/02-success-signal.png)

**Stack outputs**

![Stack outputs](screenshots/03-stack-outputs.png)

## Phase 2 — Shell with no internet
- `cap5-app` has **no public IPv4 address** and no Elastic IP.
- `cap5-private-rt` has only two routes: `10.50.0.0/16 → local` and the S3 prefix list `pl-63a5400a → vpce-…` (the gateway endpoint). **No `0.0.0.0/0`.**
- Session Manager still connected. The SSM agent reached Systems Manager through the three interface endpoints (`ssm`, `ssmmessages`, `ec2messages`), over HTTPS to the endpoint security group, with no NAT, no IGW and no inbound rules.
- Proof: `curl -s -m 5 https://checkip.amazonaws.com` timed out → `NO INTERNET (expected)`. In the mid-module lab the same command printed the NAT's public IP.

**Evidence**:

**Instance no public ip**

![Instance no public ip](screenshots/04-instance-no-public-ip.png)

**Route table no default route**

![Route table no default route](screenshots/05-route-table-no-default-route.png)

**Session manager no internet**

![Session manager no internet](screenshots/06-session-manager-no-internet.png)

**Troubleshooting: `/etc/motd` was empty.** The user data wrote "Provisioned by CloudFormation stack cap5" to `/etc/motd`, but `cat` showed nothing.
- `ls -l /etc/motd` → it's a **symlink** to `/var/lib/update-motd/motd`. On Amazon Linux, the `update-motd` service generates that file, so it replaced what my script wrote. The write worked; the system overwrote it.
- `/var/log/cloud-init-output.log` showed the user data really ran: `aws-cfn-bootstrap ... is already installed` (the helper scripts come preinstalled on AL2023, so `dnf` had nothing to do), then cloud-init finished at 22:48:04 UTC, just before CloudFormation received the SUCCESS signal at 22:48:17 UTC.
- Bonus proof: `dnf` downloaded the Amazon Linux repo metadata (72 MB/s) with **no internet**. The repos are hosted in S3, so the traffic went through the free S3 gateway endpoint.
- Lesson: check `/var/log/cloud-init-output.log` first when bootstrapping looks wrong, and don't write custom banners straight to `/etc/motd` on Amazon Linux (use a script in `/etc/update-motd.d/` instead).

**Evidence**:

**Motd symlink cloud init log**

![Motd symlink cloud init log](screenshots/07-motd-symlink-cloud-init-log.png)

## Phase 3 — Secret and bucket
**Allowed** (everything went through VPC endpoints, with no internet):
- `secretsmanager get-secret-value` on `cap5/app/db-…` → printed only `user = appuser`, through the Secrets Manager interface endpoint
- `s3 cp` and `s3 ls` on `cap5-data-…-v1` → uploaded and listed `data.txt`, through the free S3 gateway endpoint

**Denied** (least privilege):
- `aws s3 ls` → AccessDenied: no `s3:ListAllMyBuckets`
- `aws secretsmanager list-secrets` → AccessDeniedException: no `secretsmanager:ListSecrets`

Both errors say *"because no identity-based policy allows"*: an **implicit deny** (nothing granted it), unlike the mid-module lab's *"explicit deny"* from `lab5-deny-secret`. The role can read one secret and one bucket, and it can't even find out what other secrets or buckets exist.

I printed only the username because it proves the role can read the secret without exposing the password. The same reason I didn't screenshot the IMDS credentials in the mid-module lab.

**Evidence** (account ID redacted):

**Secret bucket least privilege**

![Secret bucket least privilege](screenshots/08-secret-bucket-least-privilege.png)

## Phase 4 — Run Command and Patch Manager
**Run Command (`AWS-RunShellScript`), targeted by tag `Role = app`:** 1 target, 1 completed, 0 errors. Output: hostname `ip-10-50-11-131`, up 37 min, Amazon Linux 2023. No SSH, no open port, no interactive session: the command went out through Systems Manager, and the result came back through the console. With 500 instances tagged `Role = app`, the same run would hit all of them, with rate control and error thresholds.

**Patch Manager scan (`AWS-RunPatchBaseline`, Operation = Scan, same tag):** Success in about 1 minute → **Compliant**: 74 patches installed, 0 missing, 0 failed, 0 pending reboot.
- One document works on every OS. Steps 1 (`PatchWindows`) and 3 (`PatchMacOS`) were skipped by their preconditions, and only step 2 (`PatchLinux`) ran.
- It worked with no internet: the patch tooling downloaded from S3 (`s3.us-east-1.amazonaws.com/aws-ssm-us-east-1/...`) and `dnf makecache` refreshed the repos, both through the S3 gateway endpoint.
- The log shows the baseline it used: **`AWS-AmazonLinux2023DefaultPatchBaseline`**. Its approval rules approve **Security** patches of **Critical/Important** severity and **Bugfix** patches, each **7 days** after release. The repo had thousands of packages available, but the instance only has to have the *approved* ones to be compliant.
- `Patch Group:` was blank, so the instance got the default baseline. A `Patch Group` tag would let different servers (say, prod vs dev) use different baselines.

**What decides *what* and *when*:**
- **Patch baseline = WHAT.** The approval rules decide which patches count (classification, severity, auto-approve delay, plus explicit approve/reject lists).
- **Maintenance window = WHEN.** It's a scheduled slot (for example, the second Sunday of each month, 2–4 AM) that runs `AWS-RunPatchBaseline` with **Install** against the targets, so patching and any reboots happen during approved downtime. (Today I used **Scan**, which only reports. **Install** with the default `RebootIfNeeded` can reboot the server, which is why it belongs in a window.)

**Evidence**:

**Run command document**

![Run command document](screenshots/09-run-command-document.png)

**Run command tag target**

![Run command tag target](screenshots/10-run-command-tag-target.png)

**Run command success**

![Run command success](screenshots/11-run-command-success.png)

**Run command output**

![Run command output](screenshots/12-run-command-output.png)

**Patch baseline document**

![Patch baseline document](screenshots/13-patch-baseline-document.png)

**Patch scan parameters**

![Patch scan parameters](screenshots/14-patch-scan-parameters.png)

**Patch scan tag target**

![Patch scan tag target](screenshots/15-patch-scan-tag-target.png)

**Patch scan in progress**

![Patch scan in progress](screenshots/16-patch-scan-in-progress.png)

**Patch scan success**

![Patch scan success](screenshots/17-patch-scan-success.png)

**Patch step1 windows skipped**

![Patch step1 windows skipped](screenshots/18-patch-step1-windows-skipped.png)

**Patch step2 linux**

![Patch step2 linux](screenshots/19-patch-step2-linux.png)

**Patch step3 macos skipped**

![Patch step3 macos skipped](screenshots/20-patch-step3-macos-skipped.png)

**Patch dashboard**

![Patch dashboard](screenshots/21-patch-dashboard.png)

**Patch compliance report**

![Patch compliance report](screenshots/22-patch-compliance-report.png)

**Fleet manager patches**

![Fleet manager patches](screenshots/23-fleet-manager-patches.png)

## Phase 5 — Drift
**Attempt 1: drift detection missed it.** I added SSH (port 22, my IP) to `cap5-AppSecurityGroup-…` in the console. Detect drift → still **IN_SYNC**. The template never sets `SecurityGroupIngress` on that group, and CloudFormation only checks properties **explicitly set in the template**, so the open SSH rule was invisible to it. **Drift detection isn't a security control**: catching "port 22 open" no matter how it was created is AWS Config's job (for example, the `restricted-ssh` rule). I removed the rule by hand, because CloudFormation didn't know it existed.

**Attempt 2: drift detected.** I added the same SSH rule to `cap5-EndpointSecurityGroup-…`, whose inbound rules the template *does* define (HTTPS 443 from `10.50.0.0/16` only).
- Detect drift → stack **DRIFTED**, `EndpointSecurityGroup` **MODIFIED**
- Drift details: `SecurityGroupIngress.0` → **ADD** `{CidrIp: <my IP>/32, FromPort: 22, ...}`. Expected showed 443 only; actual showed 22 + 443.
- The console also offered a **drift-aware change set** ("bring all stack resources in line with the template") as an automated way to revert drift.
- Fix: deleted the SSH rule → Detect drift → **IN_SYNC** (19:01:43)

**Where the change should have been made:** if the team really needed the SSH rule, it should be added to the CloudFormation template, then deployed through a change set (reviewed first, ideally as a Git pull request), so the template stays the single source of truth and the change is reviewed and recorded.

**Evidence**:

**Ssh rule added app sg**

![Ssh rule added app sg](screenshots/24-ssh-rule-added-app-sg.png)

**Drift still in sync**

![Drift still in sync](screenshots/25-drift-still-in-sync.png)

**Ssh rule added endpoint sg**

![Ssh rule added endpoint sg](screenshots/26-ssh-rule-added-endpoint-sg.png)

**Stack drifted**

![Stack drifted](screenshots/27-stack-drifted.png)

**Endpoint sg modified**

![Endpoint sg modified](screenshots/28-endpoint-sg-modified.png)

**Drift details diff**

![Drift details diff](screenshots/29-drift-details-diff.png)

**Back in sync**

![Back in sync](screenshots/30-back-in-sync.png)

## Phase 6 — Change sets
**6a. Safe change, executed:** `CpuAlarmThreshold` 70 → 80. The change set showed **1 change**: `CpuHighAlarm`, **Modify**, **Replacement: False**. I executed it → `CpuHighAlarm` UPDATE_COMPLETE → stack **UPDATE_COMPLETE** (19:11). Nothing else was touched.

**6b. Dangerous change, refused:** `DataVersion` v1 → v2 (part of the bucket name). The change set showed **3 changes**:
- `DataBucket`: **Replacement: True**, Policy action **ReplaceAndDelete**. A bucket name can't change in place, so CloudFormation would create `cap5-data-…-v2` and **delete** `…-v1`, along with `data.txt`.
- `DataBucketPolicy`: **Replacement: True / ReplaceAndDelete**, because the policy is attached to the bucket being replaced.
- `AppRole`: **Modify, Replacement: False**. Its inline policy just updates to the new bucket's ARN.
- Validations summary: **0 FAIL, 1 WARN**. The **Deployment validations** tab: `DataBucket`, **"Bucket is not empty"**: *"You must either delete all objects and versions or use the deletion policy to retain it, otherwise the delete operation will fail."* CloudFormation checked the live bucket before deploying, found `data.txt`, and warned that the delete step would fail. Its suggested fix is the same Retain policy as my Think answer.

I **deleted this change set (and every other unexecuted change set) without executing it**: a data-loss change caught before it happened.

**Which setting would protect the data:** set the bucket to **Retain** instead of Delete, so the old bucket and its data stay when the stack replaces it. Precisely: **`UpdateReplacePolicy: Retain`** covers replacement during an *update* (this case), and **`DeletionPolicy: Retain`** covers the stack being *deleted* or the resource being removed from the template. The template sets both to Delete so the lab cleans up in one click; in production, data stores usually get both set to Retain. Retain doesn't move the data, though: the stack would point at the new, empty bucket, the old bucket would no longer be managed by the stack, and the data would have to be copied over.

**Evidence**:

**Changeset threshold params**

![Changeset threshold params](screenshots/31-changeset-threshold-params.png)

**Changeset modify no replacement**

![Changeset modify no replacement](screenshots/32-changeset-modify-no-replacement.png)

**Update complete**

![Update complete](screenshots/33-update-complete.png)

**Changeset dataversion params**

![Changeset dataversion params](screenshots/34-changeset-dataversion-params.png)

**Changeset replacement true**

![Changeset replacement true](screenshots/35-changeset-replacement-true.png)

**Validation bucket not empty**

![Validation bucket not empty](screenshots/36-validation-bucket-not-empty.png)

## Phase 7 — Alert
Stopped `cap5-app` → the SNS email arrived as one readable sentence: **"Capstone instance i-0c6f03011162bd0d8 is now stopped."**

In Lab 5.5 the same kind of alert arrived as the raw event JSON. Here, the EventBridge rule's **input transformer** pulled two fields out of the event (`$.detail.instance-id` → `<instance>`, `$.detail.state` → `<state>`) and dropped them into a template sentence before sending it to SNS. The rule's pattern also matched **only this instance** (`instance-id: [!Ref AppInstance]`) and only `stopped` or `terminated`, so other instances in the account don't trigger it. (The quotation marks in the email come from the template string being sent as JSON text.)

**Evidence** (email address not shown):

**Instance stopped**

![Instance stopped](screenshots/37-instance-stopped.png)

**Readable stop alert**

![Readable stop alert](screenshots/38-readable-stop-alert.png)

## Phase 8 — Teardown
1. Emptied `cap5-data-db15615-v1` (all versions), because CloudFormation can't delete a bucket with objects in it (the same warning from Phase 6).
2. Deleted stack `cap5` → **DELETE_COMPLETE** at 19:44, about 5 minutes, removing resources in reverse dependency order (alarm, topic policy and bucket policy first, the VPC last). One delete removed everything the template created: endpoints, instance, launch template, role, bucket, secret, topic, alarm, rule and VPC.
3. **The secret:** I expected it to show as "scheduled for deletion" with a recovery window, but even with **Show secrets scheduled for deletion** turned on, the list was empty. When CloudFormation deletes an `AWS::SecretsManager::Secret`, it calls Secrets Manager with **force-delete-without-recovery**, so the secret is gone immediately and the name can be reused. A secret deleted by hand gets a 7–30 day recovery window. Lesson: the same action can behave differently depending on *who* performs it, so check the actual behavior instead of assuming.

Compared with the mid-module lab's 7-step manual cleanup (NAT first, then the Elastic IP, and so on), this was two steps: empty the bucket, delete the stack.

**Evidence**:

**Stack delete in progress**

![Stack delete in progress](screenshots/39-stack-delete-in-progress.png)

**Stack delete complete**

![Stack delete complete](screenshots/40-stack-delete-complete.png)

**Secrets list empty**

![Secrets list empty](screenshots/41-secrets-list-empty.png)

## Reflection

**1. Six endpoints, and what no NAT means.** The `ssm`, `ssmmessages`, `ec2messages`, `secretsmanager` and `cloudformation` interface endpoints, plus the `s3` gateway endpoint, let the VPC talk to those specific AWS services without a NAT or any internet connection.
- `ssm`: the SSM agent registers with Systems Manager and gets its instructions
- `ssmmessages`: the Session Manager shell channel
- `ec2messages`: agent messaging for Run Command and Patch Manager
- `secretsmanager`: the app reads its database secret (`GetSecretValue`)
- `cloudformation`: `cfn-signal` reports "ready" so the stack can finish
- `s3` (gateway, free): the data bucket, the Amazon Linux package repos and the patch tooling

What it **can't** do that a NAT would allow: reach the public internet, for example pulling code from GitHub, installing from pip/npm, or calling third-party APIs. Anything it needs has to come through an AWS service endpoint.

**2. Why build-and-delete from a template is a security improvement.** It guarantees every resource in the stack gets deleted, so there's no more "oops, I forgot to stop or delete this service and it's running up the AWS bill." The security side of the same point: **forgotten resources are the ones nobody patches or watches.** A leftover instance, an open security group, an unused IAM role or a stray bucket is attack surface no one remembers owning. With a template, every resource is listed in one reviewed file, nothing exists outside it, and teardown leaves no orphaned credentials, roles or open ports. And because the template is a known-good baseline, the environment comes back the same secure way every time.

**3. Stand-up answer to "just add the SSH rule in the console."** "Faster, maybe, but it causes drift: the live environment no longer matches the template, and the change skips review and leaves no record. Worse, Phase 5 showed CloudFormation might not even notice: on a group whose rules the template doesn't define, drift detection stayed IN_SYNC with port 22 open. And the rule isn't reliably permanent either. The next stack update to that group can silently remove it. If we need it, put it in the template and ship it through a change set."
