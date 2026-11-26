# Results — Lab 5.4 (S3)

## What happened
- **Versioning:** after `aws s3 rm`, `list-object-versions` showed two versions plus a **delete marker** (`IsLatest: true`). Deleting the marker brought back "version 2".
- **Reading version output:** each list (`Versions`, `DeleteMarkers`) is newest-first, but the lists aren't one timeline. Adding `LastModified` showed the marker was the newest change overall.
- **Storage classes:** uploaded Standard, Standard-IA, One Zone-IA and Deep Archive objects. My first `archive.txt` went up as Standard by mistake; re-uploading it with `--storage-class DEEP_ARCHIVE` created a **new version** on top (versioning was on), rather than moving it.
- **Lifecycle rule `lab54-cost`:** Standard-IA at 30 days, Deep Archive at 90, expire at 2,555 days (~7 years); noncurrent versions to Deep Archive at 30 days and deleted at 365.
- **Presigned URL:** worked in a private window, the unsigned URL returned AccessDenied, and after 5 minutes the presigned URL returned **"Request has expired"**.
- **HTTPS-only policy:** the same valid signature over HTTP returned AccessDenied *"with an explicit deny in a resource-based policy"*; over HTTPS it returned the data.
- **Object Lock (governance):** the version showed `Mode: GOVERNANCE` with a retain-until date; the delete was **refused** until I added `--bypass-governance-retention`.

## What surprised me
- The console won't let **"Delete expired object delete markers"** be combined with **"Expire current versions"** in one rule, because both live in the rule's Expiration setting.
- Lifecycle has a **default minimum object size of 128 KB** for transitions, so tiny test files would never actually transition.
- The presigned URL contained an `ASIA…` key and a `Security-Token`, because CloudShell signs with **temporary** credentials. The URL stops working at its expiry or when those credentials expire, whichever comes first.
- The console's Object Lock settings now include **"Variable retention with event hold"** alongside fixed retention.

## Reflection
**1. Versioning vs Object Lock.** Versioning is an undo button for accidental overwrites and deletes, but anyone with `s3:DeleteObjectVersion` can still permanently delete a version. **Object Lock** guarantees a version can't be deleted or overwritten until a set date (WORM): governance mode when special users may override it, **compliance mode** when nobody, root included, may. They're used together.

**2. Why did HTTP fail even with a valid signature?** The signature only proves who signed the request; the bucket policy decides whether it's allowed. The request matched `aws:SecureTransport = false`, so the explicit Deny applied, and explicit deny beats everything.

**3. Millions of files with unpredictable access?** **S3 Intelligent-Tiering**: it moves objects between tiers automatically. The cost is a small **per-object monitoring fee**, with no retrieval fees; objects under 128 KB aren't monitored.

## 🔐 Security habits
- Redacted the account ID and IAM username from the HTTP-denied screenshot, and blacked out the presigned URL's access key, token and signature (expired, but still credentials).
