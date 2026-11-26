# Module 5 Capstone — The Private, Keyless App Server

**Scenario:** a defense customer wants an application server that has **no internet access at all**: no internet gateway, no NAT gateway, no SSH, no access keys. Admins still need a shell, the fleet still needs patching, and the app still needs a database password that isn't sitting in code. And it all has to be **built from code**, so it can be reviewed, repeated and torn down.

You'll deploy it from one CloudFormation template (`capstone.yaml`), then operate it, break it and fix it.

| Phase | What you prove | Lessons |
|---|---|---|
| 1. Deploy the stack | Infrastructure from code; CloudFormation waits for a real "ready" signal | 5.6 |
| 2. Get in with no internet | Session Manager through VPC endpoints, no NAT, no SSH | 5.3, 5.6 |
| 3. Use the secret and the bucket | Least-privilege role; secret from Secrets Manager; S3 through the gateway endpoint | 5.1, 5.4, 5.6 |
| 4. Operate the fleet | Run Command by tag; a Patch Manager scan | 5.6 |
| 5. Cause drift, then fix it | A hand edit shows as DRIFTED | 5.6 |
| 6. Change sets | A safe Modify vs a dangerous Replacement | 5.6 |
| 7. Alerts | EventBridge + a readable SNS message | 5.5 |
| 8. Tear it all down | One delete removes everything | 5.6 |

**Time:** about 2 hours. You can stop between phases; just don't leave the stack running overnight.

**Cost:** about **$0.05–0.06 per hour** while the stack exists. That's five interface endpoints at about $0.01/hour each, plus the secret at $0.40/month prorated. The t3.micro is free tier and there's **no NAT gateway**. A 2–3 hour session costs well under $0.25.

---

## Before you start

- [ ] Signed in as your IAM admin (not root), Region **us-east-1**
- [ ] $5 budget alert still exists
- [ ] Your name suffix (lowercase, e.g. `db15615`): `__________`
- [ ] `capstone.yaml` is in this folder. Open it in VS Code and **read it top to bottom once** before deploying. Every block has a comment explaining it.

✏️ **Read-through questions** (answer in `SOLUTION.md`):
1. Find the route table. What route is *missing*, and what does that mean for the instance?
2. Which resource makes sure the instance only accepts IMDSv2?
3. Where is the database password in this template? (Trick question. Explain.)

---

## Phase 1 — Deploy the stack

1. **CloudFormation → Create stack → With new resources → Upload a template file** → choose `capstone.yaml` → Next.
2. Stack name: `cap5`. Parameters:
   - `AlertEmail`: your email
   - `NameSuffix`: your suffix
   - Leave the rest at their defaults
3. Next → on the options page, leave the defaults. At the bottom, tick **"I acknowledge that AWS CloudFormation might create IAM resources"** → **Submit**.
4. Open the **Events** tab and watch. It takes about 5–8 minutes.
5. Confirm the **SNS subscription email** when it arrives.

✅ **Check:**
- Resources are created in dependency order. The endpoints come before the instance because of `DependsOn`.
- `AppInstance` sits in **CREATE_IN_PROGRESS** for a few minutes *after* EC2 reports it running. That's the **CreationPolicy** waiting for `cfn-signal`.
- When the signal arrives, you see **"Received SUCCESS signal"** in Events, then **CREATE_COMPLETE**.
- **Outputs** tab: note `InstanceId`, `BucketName` and `SecretName`.

📸 Screenshot: the Events tab showing the SUCCESS signal, and the Outputs tab.

> **If it rolls back:** read the **first** red FAILED event in Events; that's the real cause. Everything after it is just the rollback. A signal **timeout** after 15 minutes means the instance couldn't reach CloudFormation or couldn't install the helper scripts. Send me the event and we'll fix it. A failed create cleans itself up, and you redeploy with a new stack name.

---

## Phase 2 — Get a shell with no internet

1. **EC2 → Instances → `cap5-app`.** Note it has **no public IP**.
2. **VPC → Route tables → `cap5-private-rt` → Routes.** There's only `local` plus the S3 prefix-list route. **No `0.0.0.0/0`.**
3. **Connect → Session Manager → Connect.**

✅ **Check:** you're in. The instance has no internet route, no NAT and no open ports. The SSM agent reached Systems Manager through the **three interface endpoints** (`ssm`, `ssmmessages`, `ec2messages`).

Now prove there's no internet:

```bash
cd ~
cat /etc/motd                                         # written by your user data
curl -s -m 5 https://checkip.amazonaws.com || echo "NO INTERNET (expected)"
```

✅ **Check:** `curl` times out. Compare with the mid-module lab, where the same command printed the NAT's IP. Same Session Manager, completely different network design.

📸 Screenshot: the Routes tab, and the shell showing `NO INTERNET (expected)`.

---

## Phase 3 — Use the secret and the bucket (least privilege)

Still in the Session Manager shell (replace the names with your Outputs):

```bash
SECRET=cap5/app/db-<suffix>
BUCKET=cap5-data-<suffix>-v1

# 1. Read the secret through the Secrets Manager endpoint.
#    Print ONLY the username, never the password.
aws secretsmanager get-secret-value --secret-id $SECRET \
  --query SecretString --output text | python3 -c "import sys,json; print('user =', json.load(sys.stdin)['username'])"

# 2. Write and read the bucket through the free S3 gateway endpoint
echo "capstone data" > data.txt
aws s3 cp data.txt s3://$BUCKET/data.txt
aws s3 ls s3://$BUCKET/

# 3. Least privilege: what this role can NOT do
aws s3 ls                                   # AccessDenied (no ListAllMyBuckets)
aws secretsmanager list-secrets             # AccessDenied (only GetSecretValue on ONE secret)
```

✅ **Check:**
- The username prints, and the password never appears on screen.
- The S3 copy and list work with no internet access, through the gateway endpoint.
- Both "can NOT do" commands are refused.

> ⚠️ Never print the full secret in a screenshot or a repo. Printing only the username *proves* access without exposing anything. That's the same habit as skipping the IMDS credentials screenshot.

📸 Screenshot: the username line, the S3 commands, and both AccessDenied errors.

---

## Phase 4 — Operate the fleet with Systems Manager

### 4a. Run Command, targeted by tag
1. **Systems Manager → Run Command → Run command.**
2. Document: **`AWS-RunShellScript`**.
3. Commands:
   ```
   hostname
   uptime
   cat /etc/os-release | head -2
   ```
4. Targets: **Specify instance tags** → key `Role`, value `app` → **Add**.
5. Leave the rate control defaults → **Run**.
6. When the status is **Success**, open the instance ID → **Output**.

✅ **Check:** the command ran on every instance tagged `Role=app` (one here, but it could be 500), with no SSH and no shell session. That's what "manage the fleet by tag" means.

### 4b. Patch Manager scan
1. **Run command** again, document **`AWS-RunPatchBaseline`**.
2. Operation: **Scan** (not Install). Same tag target → **Run**.
3. When it's done: **Systems Manager → Patch Manager → Compliance reporting** (or **Compliance** in the left menu).

✅ **Check:** the instance shows **Compliant** or **Non-compliant** against the default Amazon Linux baseline. It got its patch data through the S3 gateway endpoint, still with no internet.

✏️ **Think:** in production you'd run **Install** inside a **maintenance window** every month. Which two Patch Manager pieces decide *what* gets installed and *when*?

📸 Screenshot: the Run Command output, and the patch compliance result.

---

## Phase 5 — Cause drift, find it, fix it

> **Lesson learned the hard way:** CloudFormation drift detection only checks properties that are **explicitly set in the template**. `cap5-app-sg` doesn't define any inbound rules, so adding SSH to it is **invisible** to drift detection: the stack still shows IN_SYNC. (AWS Config rules such as `restricted-ssh` catch that kind of change; that's Module 8.) So we cause drift on a property the template *does* define.

1. **EC2 → Security Groups → `cap5-endpoint-sg` → Edit inbound rules → Add rule:** SSH, port 22, source **My IP** → Save. (The template defines this group's inbound rules: HTTPS from 10.50.0.0/16 only.)
2. **CloudFormation → `cap5` → Stack actions → Detect drift.** Wait about a minute, **refresh**, then **Stack actions → View drift results**.

✅ **Check:**
- The stack is **DRIFTED**, and `EndpointSecurityGroup` is **MODIFIED**.
- Select it → **View drift details**: the expected ingress (443 only) shows next to the actual ingress (443 + 22).

3. Fix it the right way: **delete the SSH rule** so the live resource matches the template again.
4. **Detect drift** again.

✅ **Check:** the stack is back to **IN_SYNC**.

✏️ **Think:** the template is the source of truth. If the team really needed that rule, where should the change have been made instead?

📸 Screenshot: the DRIFTED result with the details diff, then IN_SYNC.

---

## Phase 6 — Change sets: a safe change vs a dangerous one

### 6a. A safe change
1. **Stack actions → Create change set for current stack** → **Use current template** → Next.
2. Change only `CpuAlarmThreshold`: **70 → 80** → Next → Next → **Submit**.
3. Open the change set and read the **Changes** list.

✅ **Check:** one change, `CpuHighAlarm`, action **Modify**, **Replacement: False**. That's safe, so **Execute change set**.

### 6b. A dangerous change (preview only, **do not execute**)
1. Create another change set with the current template, and change `DataVersion`: **v1 → v2**.
2. Read the changes.

✅ **Check:**
- `DataBucket` shows **Replacement: True**. A bucket name can't be changed in place, so CloudFormation would create a new bucket and **delete the old one**, along with your `data.txt`. Other resources that reference the bucket (the bucket policy, the role's policy) show as Modify too.
- **Delete this change set without executing it.** You just caught a data-loss change before it happened, which is the whole point of change sets.

✏️ **Think:** which template setting would have protected the bucket's data even if someone executed it? (Look at the top of `DataBucket`.)

📸 Screenshot: both change sets' Changes lists, with Replacement False vs True.

---

## Phase 7 — The alert

1. **EC2 → `cap5-app` → Instance state → Stop.**
2. Check your email.

✅ **Check:** the email says something like **"Capstone instance i-0… is now stopped."**, a readable sentence instead of raw JSON. The template's **input transformer** on the EventBridge target did that, which is the improvement from Lab 5.5.

3. Start the instance again if you want to repeat anything.

📸 Screenshot: the email (crop out your address, or send it to me to redact).

---

## Phase 8 — Tear it all down

1. **S3 → `cap5-data-<suffix>-v1` → Empty** (type `permanently delete`). The bucket is versioned, so Empty removes every version.
2. **CloudFormation → `cap5` → Delete.**
3. Watch Events until the stack is gone.

✅ **Check:**
- Everything you deployed is removed in reverse dependency order: endpoints, instance, VPC, role, topic, alarm, rule. That's one click, compared with the mid-module lab's seven-step manual cleanup.
- The secret is deleted **immediately**: when CloudFormation deletes an `AWS::SecretsManager::Secret`, it uses force-delete-without-recovery, so there's no recovery window and you can reuse the name right away. (A secret deleted by hand in the console or CLI gets a 7–30 day recovery window instead.)

> **If the delete fails:** it's almost always the bucket still holding objects or versions. Empty it, then delete the stack again.

---

## Verification checklist

- [ ] The stack waited for a **SUCCESS signal** before reaching CREATE_COMPLETE
- [ ] I got a shell on an instance with **no internet, no NAT, no SSH**
- [ ] `curl` to the internet timed out from inside
- [ ] I read the secret's username without exposing the password
- [ ] The role could read its one secret and its one bucket, and nothing else
- [ ] Run Command ran by **tag**, and a Patch Manager **Scan** reported compliance
- [ ] I caused drift, saw **DRIFTED**, fixed it and saw **IN_SYNC**
- [ ] I executed a **Modify** change set and refused a **Replacement** change set
- [ ] The stop alert arrived as a readable sentence
- [ ] The stack is deleted

## Reflect (in `SOLUTION.md`)

1. This design has no NAT gateway. List the **six** endpoints it uses and what each one is for. Then name one thing this server **can't** do that a NAT would allow.
2. Compare cleanup here with the mid-module lab. Besides saving time, why is "build and delete from a template" a **security** improvement?
3. A teammate says, "Just add the SSH rule in the console; it's faster." Using what you saw in Phase 5, explain what's wrong with that, in two or three sentences you could actually say in a stand-up.
