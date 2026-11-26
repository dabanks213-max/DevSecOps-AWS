# Lab 5.4 — S3: versioning, storage classes, lifecycle, presigned URLs, HTTPS-only and Object Lock

**Goal:** work with the S3 features the exams test hardest. You'll recover a "deleted" file, see an archived object refuse to download, share a private file for five minutes, force HTTPS with a bucket policy, and watch Object Lock refuse a delete.

**Time:** about 60 minutes. **Cost:** a few tiny objects, so cents at most. One object goes to Glacier Deep Archive, which has a 180-day minimum charge, but for a 1 KB file that's a fraction of a cent.

You'll use the **console** plus **AWS CloudShell** (the `>_` icon in the console's top bar). CloudShell has the AWS CLI ready, signed in as you, with nothing to install.

| Part | What you prove |
|---|---|
| 1. Bucket defaults | Block Public Access on, ACLs off, encryption on by default |
| 2. Versioning | Overwrites and deletes are recoverable |
| 3. Storage classes | Classes differ in retrieval, not durability; Deep Archive needs a restore |
| 4. Lifecycle rule | Automating the Cost pillar |
| 5. Presigned URL | Temporary access to one private object |
| 6. HTTPS-only policy | Enforcing on a bucket = a policy with a Deny |
| 7. Object Lock (governance) | WORM: deletes refused until retention ends |

---

## 0. Before you start

- [ ] Signed in as an IAM admin (not root); $5 Budget alert exists.
- [ ] Region: `__________`; name suffix `<sfx>`: `__________`
- [ ] CloudShell is open in the same Region.

---

## Part 1 — Create the bucket and look at the defaults

1. **S3 → Create bucket** `lab54-<sfx>`. Leave everything at the defaults → **Create**.
2. Open the bucket → **Permissions** and **Properties**, and note:
   - **Block Public Access:** all four settings **On**
   - **Object Ownership:** **Bucket owner enforced** (ACLs disabled)
   - **Default encryption:** **SSE-S3**

✅ **Check:** you never chose any of that. A brand-new bucket is private and encrypted by default.

---

## Part 2 — Versioning: undo for your bucket

1. **Properties → Bucket Versioning → Edit → Enable → Save.**
2. In CloudShell:

```bash
B=lab54-<sfx>
echo "version 1" > notes.txt && aws s3 cp notes.txt s3://$B/notes.txt
echo "version 2" > notes.txt && aws s3 cp notes.txt s3://$B/notes.txt
aws s3 cp s3://$B/notes.txt -          # shows "version 2"
aws s3 rm s3://$B/notes.txt            # "delete" it
aws s3 ls s3://$B/                     # it looks gone
aws s3api list-object-versions --bucket $B --prefix notes.txt \
  --query '{Versions:Versions[].{Id:VersionId,Latest:IsLatest},DeleteMarkers:DeleteMarkers[].{Id:VersionId}}'
```

✅ **Check:** two versions still exist, plus a **delete marker**. The "delete" just hid the file.

3. Recover it by deleting the delete marker (paste its Id):

```bash
aws s3api delete-object --bucket $B --key notes.txt --version-id <DELETE_MARKER_ID>
aws s3 cp s3://$B/notes.txt -          # "version 2" is back
```

In the console you can see the same thing: turn on **Show versions** in the object list.

✏️ **Think:** you just recovered from an accidental delete with no backup system. Which exam practice question was this?

---

## Part 3 — Storage classes on upload

```bash
echo "hot data"     > hot.txt     && aws s3 cp hot.txt     s3://$B/hot.txt
echo "rarely read"  > ia.txt      && aws s3 cp ia.txt      s3://$B/ia.txt      --storage-class STANDARD_IA
echo "re-creatable" > onezone.txt && aws s3 cp onezone.txt s3://$B/onezone.txt --storage-class ONEZONE_IA
echo "compliance"   > archive.txt && aws s3 cp archive.txt s3://$B/archive.txt --storage-class DEEP_ARCHIVE
aws s3api list-objects-v2 --bucket $B --query 'Contents[].{Key:Key,Class:StorageClass}' --output table
```

Now try to read the archived object:

```bash
aws s3 cp s3://$B/archive.txt -
```

✅ **Check:** the IA and One Zone-IA files download instantly, but `archive.txt` fails with an **InvalidObjectState** error. Deep Archive objects must be **restored** first, which takes hours. That's why it's the cheapest class, and why it only fits data you almost never read.

(You don't need to wait for it, but this is how a restore is requested:)

```bash
aws s3api restore-object --bucket $B --key archive.txt \
  --restore-request '{"Days":1,"GlacierJobParameters":{"Tier":"Standard"}}'
```

---

## Part 4 — A lifecycle rule (the Cost pillar on autopilot)

**Management → Lifecycle rules → Create lifecycle rule:**

1. Name `lab54-cost`, scope **Apply to all objects** (acknowledge the warning).
2. Actions, ticked:
   - **Transition current versions:** Standard-IA after **30** days, Glacier Deep Archive after **90** days
   - **Transition noncurrent versions:** Glacier Deep Archive after **30** days
   - **Expire current versions** after **2555** days (about 7 years)
   - **Permanently delete noncurrent versions** after **365** days
   - **Delete expired object delete markers or incomplete multipart uploads:** incomplete uploads after **7** days
3. Review the timeline the console draws → **Create rule**.

✅ **Check:** you can't watch it run in an hour, but read the timeline. You designed the 7-year audit-log answer from your 5.4 explain-it-back, plus cleanup of old versions and abandoned uploads, which is a common hidden cost.

✏️ **Notice:** the console won't let you move objects to Standard-IA before 30 days. That matches the class's 30-day minimum.

---

## Part 5 — Presigned URL: five minutes of access, nothing public

```bash
aws s3 presign s3://$B/hot.txt --expires-in 300
```

1. Copy the URL and open it in a **private/incognito** browser window. It downloads.
2. Now try the plain object URL with no signature: `https://<bucket>.s3.<region>.amazonaws.com/hot.txt`. You get **AccessDenied**. The bucket really is private.
3. After 5 minutes, reload the presigned URL. It fails with **Request has expired**.

✅ **Check:** someone with no AWS account got one object, for a limited time, and you never touched Block Public Access.

---

## Part 6 — Force HTTPS with a bucket policy

1. First, show that plain HTTP works today. Make a fresh presigned URL, then swap `https://` for `http://`:

```bash
URL=$(aws s3 presign s3://$B/hot.txt --expires-in 300)
curl -s "${URL/https:/http:}"          # prints "hot data"
```

2. **Permissions → Bucket policy → Edit**, and paste (replace `<sfx>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::lab54-<sfx>",
        "arn:aws:s3:::lab54-<sfx>/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

3. Test both again:

```bash
URL=$(aws s3 presign s3://$B/hot.txt --expires-in 300)
curl -s "${URL/https:/http:}"          # AccessDenied
curl -s "$URL"                         # "hot data"
```

✅ **Check:** same valid signature, but HTTP is now refused and HTTPS works. To *enforce* anything on a bucket, you write a **policy with a Deny**. Encryption at rest wouldn't have stopped the HTTP request.

---

## Part 7 — Object Lock in governance mode (WORM)

> ⚠️ **Use governance mode only.** Compliance mode can't be undone by anyone, including you and root, until retention ends. In a lab that means a bucket you can't delete.

1. **Create bucket** `lab54-lock-<sfx>`. Under **Advanced settings → Object Lock: Enable** (this turns versioning on automatically) → acknowledge → **Create**.
2. **Properties → Object Lock → Edit:** default retention **On**, mode **Governance**, **1 day** → Save.
3. In CloudShell:

```bash
L=lab54-lock-<sfx>
echo "audit record" > audit.txt && aws s3 cp audit.txt s3://$L/audit.txt
V=$(aws s3api list-object-versions --bucket $L --prefix audit.txt --query 'Versions[0].VersionId' --output text)
aws s3api get-object-retention --bucket $L --key audit.txt --version-id $V
aws s3api delete-object --bucket $L --key audit.txt --version-id $V    # AccessDenied
```

✅ **Check:** the retention shows **GOVERNANCE** with a date tomorrow, and the delete of that version is **refused**.

4. Governance mode can be overridden by someone with the special permission (you, as admin), and the override is explicit:

```bash
aws s3api delete-object --bucket $L --key audit.txt --version-id $V --bypass-governance-retention
```

✏️ **Think:** this override is exactly what **compliance** mode removes. Which one fits "nobody, including admins, for 7 years"?

---

## Cleanup

- [ ] `lab54-lock-<sfx>`: if any versions remain, delete each with `--bypass-governance-retention`, then **Empty** and **Delete** the bucket
- [ ] `lab54-<sfx>`: **Empty** (this removes all versions and delete markers), then **Delete**
- [ ] Local CloudShell files can stay; they don't cost anything

---

## Verification checklist

- [ ] A new bucket is private and encrypted with no settings changed
- [ ] I recovered a deleted object by removing its delete marker
- [ ] Deep Archive refused a direct download (InvalidObjectState)
- [ ] I built a lifecycle rule for transitions, expiry, old versions and incomplete uploads
- [ ] A presigned URL worked, the unsigned URL didn't, and the presigned one expired
- [ ] The HTTPS-only policy blocked HTTP but allowed HTTPS
- [ ] Governance-mode Object Lock refused a delete until I bypassed it explicitly
- [ ] Both buckets are deleted

## Reflect

1. Versioning and Object Lock both protect data. When would you choose each one?
2. Why did the HTTP request still fail even though its signature was valid?
3. Your company stores millions of files with unpredictable access. Which class would you use instead of hand-tuning lifecycle rules, and what does it cost you?
