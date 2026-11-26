# Labs — Module 5

Each lab was run in my own AWS account (us-east-1), sized for the free tier, and **fully cleaned up** afterward. Every folder has:
- `README.md`: the lab guide I followed
- `RESULTS.md`: what happened, what surprised me, and my reflection answers
- `screenshots/`: evidence, with the account ID, username, email, IP and credentials redacted

| Lab | Lessons | Highlights |
|---|---|---|
| [`mid-module-iam-ec2-vpc`](./mid-module-iam-ec2-vpc) | 5.1–5.3 | Hand-built VPC; keyless instance role; explicit deny beats allow; NAT does nothing until the route exists; S3 gateway endpoint (31 screenshots) |
| [`5.4-s3`](./5.4-s3) | 5.4 | Delete-marker recovery; Deep Archive refuses reads; presigned URL expiry; HTTPS-only policy; Object Lock governance (16 screenshots) |
| [`5.5-cloudwatch-eventbridge`](./5.5-cloudwatch-eventbridge) | 5.5 | Agent memory metrics; alarms OK → ALARM → OK; log metric filter; Logs Insights; EventBridge stop alert; CloudTrail trace (26 screenshots) |

The module capstone, which rebuilds all of this as code with no internet access, is in [`../capstone`](../capstone).
