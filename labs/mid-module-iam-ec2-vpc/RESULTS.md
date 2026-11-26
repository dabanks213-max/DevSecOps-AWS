# Results — Mid-module lab (IAM + EC2 + VPC)

## What happened
- **VPC built by hand:** `10.20.0.0/16`, public and private subnets **paired by AZ** (public-a + private-a in us-east-1a, public-b + private-b in us-east-1b), an IGW, and two route tables. The only difference between public and private was one route: `0.0.0.0/0 → igw-…`.
- **Keyless access:** the public instance used Session Manager with **no inbound rules and no key pair**. Its role read `reports/q1.txt`; `PutObject` and `ListAllMyBuckets` were refused.
- **Explicit deny:** after adding `lab5-deny-secret`, `secret/payroll.txt` returned **403** even though `lab5-s3-read` allows `/*`.
- **Private instance:** Session Manager failed with `dial tcp …:443: i/o timeout`, proof of no network path. Creating the NAT alone **didn't fix it**; adding `0.0.0.0/0 → nat-…` to the private route table did. `curl checkip.amazonaws.com` returned the **NAT's Elastic IP**.
- **Gateway endpoint:** adding the S3 endpoint added a `pl-… → vpce-…` route automatically.

## What surprised me
- **Main route table fallback:** after I recreated the subnets, the resource map showed `lab5-private-rt` with no associations, because unassociated subnets fall back to the **main** route table. That's why the main route table should stay local-only, so a forgotten subnet fails closed.
- **`$BUCKET` was empty** in the new private-instance shell, so `aws s3 ls s3://$BUCKET` turned into a ListAllMyBuckets call and was denied. Shell variables don't carry over between Session Manager sessions.
- `echo hi > t.txt` failed with "Permission denied" because Session Manager started me in a system directory. Running `cd ~` first fixed it.
- The NAT console now offers a **Regional** availability mode.

## Reflection
**1. What did the private instance lack, and what fixed it?** It lacked a **route out**: no public IP and no default route. The NAT gateway was part of the fix, but the NAT never gives the instance an IP; the instance keeps its private address and the NAT translates it. The single change that fixed it was the **route** `0.0.0.0/0 → NAT` in the private route table.

**2. Why does `ListBucket` need the bucket ARN while `GetObject` needs `/*`?** `ListBucket` acts on the **bucket** (like `r` on a Linux directory: you can see what's in it); `GetObject` acts on **objects** inside it (like `r` on a file: you can read its contents). Each action only matches the resource type it applies to, so a wrong ARN means the permission silently never applies.

**3. How would an SCP stop an admin from removing the guardrail?** An SCP is attached through **AWS Organizations** and managed from the management account, so admins in a member account can't edit or remove it. It could deny `s3:GetObject` on `secret/*` directly, or deny `iam:DeleteRolePolicy` / `iam:PutRolePolicy` on that role. An SCP never grants anything; it only sets the outer limit.

## 🔐 Security habits
- I didn't screenshot the IMDS credentials JSON; only the `Code`/`Type`/`Expiration` lines matter as proof.
- I deleted the NAT gateway and released its Elastic IP first during cleanup, because those are what bill by the hour.

## 📸 Evidence

Screenshots in lab order (account ID, username, email, IP and credentials redacted).

**Vpc settings**

![Vpc settings](screenshots/01-vpc-settings.png)

**Subnets**

![Subnets](screenshots/02-subnets.png)

**Igw attached**

![Igw attached](screenshots/03-igw-attached.png)

**Public rt local only**

![Public rt local only](screenshots/04-public-rt-local-only.png)

**Public rt add igw route**

![Public rt add igw route](screenshots/05-public-rt-add-igw-route.png)

**Private rt details**

![Private rt details](screenshots/06-private-rt-details.png)

**Private rt associations**

![Private rt associations](screenshots/07-private-rt-associations.png)

**Resource map first layout**

![Resource map first layout](screenshots/08-resource-map-first-layout.png)

**S3 upload**

![S3 upload](screenshots/09-s3-upload.png)

**S3 upload succeeded**

![S3 upload succeeded](screenshots/10-s3-upload-succeeded.png)

**Role ssm policy**

![Role ssm policy](screenshots/11-role-ssm-policy.png)

**Role created**

![Role created](screenshots/12-role-created.png)

**Inline s3 read policy**

![Inline s3 read policy](screenshots/13-inline-s3-read-policy.png)

**Public instance running**

![Public instance running](screenshots/14-public-instance-running.png)

**Public session manager connected**

![Public session manager connected](screenshots/15-public-session-manager-connected.png)

**Least privilege tests**

![Least privilege tests](screenshots/16-least-privilege-tests.png)

**Putobject denied**

![Putobject denied](screenshots/17-putobject-denied.png)

**Role three policies**

![Role three policies](screenshots/18-role-three-policies.png)

**Deny secret policy**

![Deny secret policy](screenshots/19-deny-secret-policy.png)

**Explicit deny 403**

![Explicit deny 403](screenshots/20-explicit-deny-403.png)

**Private instance launched**

![Private instance launched](screenshots/21-private-instance-launched.png)

**Resource map paired azs**

![Resource map paired azs](screenshots/22-resource-map-paired-azs.png)

**Private not connected timeout**

![Private not connected timeout](screenshots/23-private-not-connected-timeout.png)

**Private not connected**

![Private not connected](screenshots/24-private-not-connected.png)

**Create nat gateway**

![Create nat gateway](screenshots/25-create-nat-gateway.png)

**Nat available**

![Nat available](screenshots/26-nat-available.png)

**Private rt nat route**

![Private rt nat route](screenshots/27-private-rt-nat-route.png)

**Private session manager connected**

![Private session manager connected](screenshots/28-private-session-manager-connected.png)

**S3 gateway endpoint**

![S3 gateway endpoint](screenshots/29-s3-gateway-endpoint.png)

**Private rt endpoint route**

![Private rt endpoint route](screenshots/30-private-rt-endpoint-route.png)

**Checkip nat ip and s3**

![Checkip nat ip and s3](screenshots/31-checkip-nat-ip-and-s3.png)
