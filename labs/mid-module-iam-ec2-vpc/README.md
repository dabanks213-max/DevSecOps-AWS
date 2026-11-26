# Module 5 mid-module lab — IAM + EC2 + VPC, built together

**Goal:** build a two-tier network from scratch, then prove three lessons on it at once:
- **5.1 IAM:** an instance reads S3 with **no stored keys**, least privilege holds, and an **explicit Deny** beats an Allow.
- **5.2 EC2:** launch, connect and inspect an instance and its temporary credentials.
- **5.3 VPC:** what really makes a subnet public or private, why a NAT Gateway does nothing until a **route** points at it, and what a gateway endpoint adds.

**Time:** about 90 minutes. **Cost:** almost all free tier, **except the NAT Gateway** in Part 6 (about $0.045/hour plus data). You'll create it, use it for about 15 minutes and delete it, which comes to a few cents. Don't leave it running.

| Part | What you prove |
|---|---|
| 1. VPC from scratch | Public vs private is decided by the route table |
| 2. Test bucket | A target for the instance to read |
| 3. Least-privilege role | Roles, not keys; scoped permissions |
| 4. Public instance + Session Manager | No open ports, no SSH key; temporary creds from IMDSv2 |
| 5. Explicit Deny | Deny always wins |
| 6. Private instance + NAT | Private subnet has no way out until the route exists |
| 7. Gateway endpoint | Private path to S3, added to the route table |

---

## 0. Before you start

- [ ] Signed in as an IAM admin user or role (not root).
- [ ] A **$5 AWS Budget alert** exists.
- [ ] One Region for the whole lab: `__________` (us-east-1 is fine)
- [ ] A short unique suffix for names, e.g. your initials + 4 digits: `__________` (written as `<sfx>` below)

---

## Part 1 — Build the VPC by hand (5.3)

Use **VPC → Your VPCs → Create VPC → "VPC only"** (not "VPC and more"; the point is to build each piece yourself).

1. **VPC:** name `lab5-vpc`, IPv4 CIDR `10.20.0.0/16`.
2. **Subnets** (VPC → Subnets → Create subnet, choose `lab5-vpc`). Use two different AZs, called **a** and **b** below:

| Name | AZ | CIDR |
|---|---|---|
| `lab5-public-a` | a | `10.20.1.0/24` |
| `lab5-public-b` | b | `10.20.2.0/24` |
| `lab5-private-a` | a | `10.20.11.0/24` |
| `lab5-private-b` | b | `10.20.12.0/24` |

3. **Internet Gateway:** create `lab5-igw`, then **Actions → Attach to VPC → `lab5-vpc`**.
4. **Public route table:** create `lab5-public-rt` in `lab5-vpc`.
   - **Routes → Edit → Add route:** `0.0.0.0/0` → target **Internet Gateway → `lab5-igw`**.
   - **Subnet associations:** `lab5-public-a`, `lab5-public-b`.
5. **Private route table:** create `lab5-private-rt`. **Add no default route.**
   - **Subnet associations:** `lab5-private-a`, `lab5-private-b`.

✅ **Check:** open each route table's **Routes** tab. Both have the `local` route (10.20.0.0/16). Only the public one has `0.0.0.0/0 → igw-…`. **That one line is the entire difference between public and private.**

✏️ **Think:** a `/24` has 256 addresses. How many can you actually use, and why? (Look at each subnet's **Available IPv4 addresses**.)

---

## Part 2 — A test bucket (prep for 5.1)

1. **S3 → Create bucket** `lab5-data-<sfx>`, same Region, all defaults (Block Public Access stays **on**).
2. Upload two small text files:
   - `reports/q1.txt` (any text)
   - `secret/payroll.txt` (any text)

Tip: on the upload screen, use **Add folder** or type the key with the `reports/` prefix.

---

## Part 3 — A least-privilege role (5.1)

1. **IAM → Roles → Create role → AWS service → EC2.**
2. Attach managed policy **`AmazonSSMManagedInstanceCore`** (for Session Manager).
3. Name it `lab5-ec2-role` → **Create role**.
4. Open the role → **Add permissions → Create inline policy → JSON**, and paste (replace `<sfx>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListThisBucketOnly",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::lab5-data-<sfx>"
    },
    {
      "Sid": "ReadObjectsOnly",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::lab5-data-<sfx>/*"
    }
  ]
}
```

Name it `lab5-s3-read`.

✏️ **Notice:** `ListBucket` applies to the **bucket** ARN; `GetObject` applies to **objects** (`/*`). Mixing those up is a very common policy bug.

---

## Part 4 — Public instance, no keys, no open ports (5.2)

1. **EC2 → Launch instance** `lab5-public`. AMI **Amazon Linux 2023**, type **t3.micro** or **t2.micro** (free tier).
2. Key pair: **Proceed without a key pair**.
3. **Network settings → Edit:** VPC `lab5-vpc`, subnet `lab5-public-a`, **Auto-assign public IP: Enable**.
4. Security group: new, name `lab5-sg`, **remove the SSH rule** so it has **no inbound rules**.
5. **Advanced details → IAM instance profile:** `lab5-ec2-role` → **Launch**.
6. Wait for 2/2 checks, then **Connect → Session Manager → Connect**.

✅ **Check:** you have a shell with **no inbound port and no key**. The SSM agent reached *out* through the IGW. Session Manager needs outbound access, not inbound.

Now test the role:

```bash
BUCKET=lab5-data-<sfx>
aws s3 ls s3://$BUCKET --recursive              # works: ListBucket
aws s3 cp s3://$BUCKET/reports/q1.txt -          # works: GetObject
echo hi > t.txt && aws s3 cp t.txt s3://$BUCKET/  # fails: AccessDenied (no PutObject)
aws s3 ls                                         # fails: AccessDenied (no ListAllMyBuckets)
```

✅ **Check:** reads work; write and list-all-buckets are denied. That's least privilege, enforced.

**Where did the credentials come from?** IMDSv2 (your Linux 2.1 lesson):

```bash
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/lab5-ec2-role \
  | grep -E '"Code"|"Type"|"Expiration"'
```

✅ **Check:** you see an `Expiration` timestamp only a few hours away. These are **temporary STS credentials** that rotate automatically. Nothing was ever stored on disk.

> ⚠️ Don't print or paste the full JSON anywhere. It contains working credentials, which is exactly why IMDSv2 and least privilege matter.

---

## Part 5 — Prove an explicit Deny beats an Allow (5.1)

1. Back in **IAM → `lab5-ec2-role` → Add permissions → Create inline policy → JSON**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NoPayroll",
      "Effect": "Deny",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::lab5-data-<sfx>/secret/*"
    }
  ]
}
```

Name it `lab5-deny-secret`.

2. In the instance shell (wait about 30 seconds for IAM to propagate):

```bash
aws s3 cp s3://$BUCKET/reports/q1.txt -        # still works
aws s3 cp s3://$BUCKET/secret/payroll.txt -    # AccessDenied
```

✅ **Check:** `lab5-s3-read` still **allows** `GetObject` on `/*`, but the **explicit Deny** on `secret/*` wins. Default deny → explicit allow → **explicit deny overrides**.

---

## Part 6 — Private instance: no way out until the route exists (5.3)

1. Launch a second instance `lab5-private` with the same settings, except:
   - subnet **`lab5-private-a`**
   - **Auto-assign public IP: Disable**
   - same `lab5-sg`, same `lab5-ec2-role`
2. Wait 3–4 minutes, then try **Connect → Session Manager**.

✅ **Check:** it **won't connect** (the instance shows as not connected, or Session Manager isn't available). The SSM agent has **no path out**: no public IP and no default route.

Now give it outbound-only access:

3. **VPC → NAT gateways → Create:** name `lab5-nat`, subnet **`lab5-public-a`** (the NAT lives in a *public* subnet), connectivity **Public**, **Allocate Elastic IP** → Create. Wait until **Available** (1–3 minutes).
4. **Try connecting again.** It still fails, because **nothing routes to the NAT yet**.
5. **VPC → Route tables → `lab5-private-rt` → Routes → Edit → Add:** `0.0.0.0/0` → **NAT Gateway → `lab5-nat`** → Save.
6. Wait 2–3 minutes and connect again.

✅ **Check:** Session Manager now connects. Run `curl -s https://checkip.amazonaws.com`; the IP shown is the **NAT's Elastic IP**, not the instance's (it has none). The instance can reach *out*, but nothing on the internet can start a connection *in*.

This is the exact precision point from your 5.3 explain-it-back: **the NAT does nothing until the private route table points at it.**

---

## Part 7 — A gateway endpoint for S3 (5.3)

1. **VPC → Endpoints → Create endpoint.** Service: search `s3`, choose the **Gateway** type (`com.amazonaws.<region>.s3`). VPC `lab5-vpc`. Route tables: **`lab5-private-rt`** → Create.
2. Open **`lab5-private-rt` → Routes**.

✅ **Check:** a new route appeared automatically: destination `pl-…` (the S3 prefix list) → target `vpce-…`. S3 traffic from the private subnets now uses that private path instead of the NAT, which is free and avoids NAT data-processing charges (the 5.3 practice question, now real).

From `lab5-private`, `aws s3 ls s3://$BUCKET --recursive` still works, now through the endpoint.

---

## Cleanup (in this order; the NAT goes first)

- [ ] **NAT gateway:** delete `lab5-nat` and wait for **Deleted**
- [ ] **Elastic IP:** VPC → Elastic IPs → **release** the NAT's address (it isn't released automatically)
- [ ] **EC2:** terminate `lab5-public` and `lab5-private`
- [ ] **Endpoint:** delete the S3 gateway endpoint
- [ ] **VPC:** delete `lab5-vpc`. This also removes its subnets, route tables, security group and the detached IGW. (If it complains, detach and delete `lab5-igw` first.)
- [ ] **S3:** empty, then delete `lab5-data-<sfx>`
- [ ] **IAM:** delete role `lab5-ec2-role` (its inline policies go with it)

---

## Verification checklist

- [ ] I can point to the single route that makes a subnet public
- [ ] The public instance read S3 with no keys, and couldn't write or list all buckets
- [ ] I saw the temporary credentials' `Expiration` via IMDSv2
- [ ] The explicit Deny blocked `secret/` even though `/*` was allowed
- [ ] The private instance couldn't connect until the **route** to the NAT existed, not when the NAT was merely created
- [ ] The gateway endpoint added its own prefix-list route
- [ ] Everything is cleaned up, NAT and Elastic IP included

## Reflect

1. What two things did the private instance lack before the NAT step, and which single change fixed it?
2. Why did `ListBucket` need the bucket ARN while `GetObject` needed `/*`?
3. In a real company, how would an **SCP** (5.1) stop even an admin from removing the `lab5-deny-secret` style guardrails?
