# Results — Lab 5.5 (CloudWatch and EventBridge)

## What happened
- **SNS** topic `lab55-alerts` with a confirmed email subscription.
- **Agent:** `lab55-ec2-role` (CloudWatchAgentServerPolicy + SSM core); the agent reported `status: running`, `configstatus: configured`. `mem_used_percent` appeared under **CWAgent → InstanceId**.
- **Disk metric "missing":** `disk_used_percent` was under a **different dimension group**, *InstanceId, device, fstype, path*, because disk metrics are per filesystem.
- **Memory alarm** (> 50%, 1 of 1): **OK → In alarm → OK** within about 8 minutes, with emails, while a Python process held 400 MB.
- **Logs:** `/lab55/app` received the log lines with **1-day retention** (set in the agent config).
- **Metric filter `ERROR` → `Lab55/AppErrors`** and an alarm ≥ 5. It fired on the second batch, because filters only count lines that arrive after they exist.
- **Logs Insights:** `stats count() by bin(1m)` counted errors per minute.
- **EventBridge** rule for `state = stopped` → SNS: the email contained the **raw event JSON**. CloudTrail's `StopInstances` event showed *who* stopped it.
- Skipped the optional root sign-in alert.

## What surprised me
- `chmod` on the log file failed with "Operation not permitted" without `sudo`, because root owned the file after `sudo touch` (Lesson 2.2).
- The console created an IAM role (`Amazon_EventBridge_Invoke_Sns_…`) for EventBridge to publish to SNS. The older method is a resource-based policy on the topic.
- AL2023 sets **IMDSv2: Required** by default.

## Reflection
**1. Why a role instead of access keys?** The agent sends metrics and logs to **CloudWatch** using temporary STS credentials delivered through IMDS and rotated automatically. Access keys would have to be stored on the box and rotated by hand, and if they leaked they'd keep working until someone noticed.

**2. How did the memory alarm and the stopped rule find out?** Differently. The **alarm** *pulls*: CloudWatch evaluates a metric every period against a threshold. The **EventBridge rule** is *pushed*: EC2 publishes a state-change event and the rule matches it against a pattern, with no metric or threshold involved. "When X happens, do Y" → EventBridge; "when a value crosses a threshold" → alarm.

**3. A security log pattern worth a metric filter?** Failed logins: many wrong username/password attempts in a short time can mean a brute-force attack. For example, sshd `Failed password` ≥ 10 in 5 minutes, or CloudTrail `ConsoleLogin` failures, both standard CIS Benchmark alarms.

## 🔐 Security habits
- Redacted the account ID, email, IAM username, **home IP address** and the temporary access key from the CloudTrail screenshot.
