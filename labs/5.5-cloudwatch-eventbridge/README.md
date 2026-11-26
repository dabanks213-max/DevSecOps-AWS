# Lab 5.5 — CloudWatch and EventBridge

**Goal:** see monitoring and event-driven automation work end to end. You'll collect memory metrics with the CloudWatch agent, ship a log file off the box, alarm on both, and use EventBridge to react to an instance stopping. Every alert lands in your email.

**Time:** about 60–75 minutes. **Cost:** free-tier sized (one t3.micro or t2.micro, a few custom metrics and alarms). Clean up at the end and it should cost cents at most.

**What it proves from Lesson 5.5**

| Lab part | Lesson concept |
|---|---|
| 1. SNS topic | Where alarms and rules send notifications |
| 2–3. Instance + agent | Memory isn't a default EC2 metric; the agent (with a role, not keys) collects it |
| 4. Memory alarm | Alarm states, thresholds, SNS actions |
| 5. Metric filter | Turning log lines into a metric you can alarm on (your `auth-watch.sh`, as a managed service) |
| 6. Logs Insights | Investigating logs interactively |
| 7. EventBridge rule | Reacting to an event (instance stopped) with no polling |
| 8. Root sign-in alert (optional) | The CloudTrail → EventBridge → SNS pattern from the explain-it-back |

---

## 0. Before you start

- [ ] Signed in as an **IAM admin user or role**, not root (except for optional Part 8).
- [ ] A **$5 AWS Budget alert** exists (Billing → Budgets). If not, create one now.
- [ ] Pick **one Region** and stay in it for the whole lab (us-east-1 is simplest). Write it here: `__________`

---

## Part 1 — SNS topic for alerts

1. Open **SNS → Topics → Create topic**.
2. Type **Standard**, name `lab55-alerts` → **Create topic**.
3. **Create subscription** → Protocol **Email** → your address → **Create**.
4. Open your inbox and click **Confirm subscription**.

✅ **Check:** the subscription status shows **Confirmed** (refresh the page).

---

## Part 2 — IAM role and EC2 instance (no SSH, no keys)

**Role** (5.1: roles, not access keys):

1. **IAM → Roles → Create role** → Trusted entity **AWS service** → **EC2**.
2. Attach two AWS managed policies:
   - `CloudWatchAgentServerPolicy` (lets the agent publish metrics and logs)
   - `AmazonSSMManagedInstanceCore` (lets you connect with Session Manager)
3. Name it `lab55-ec2-role` → **Create role**.

**Instance** (5.2):

1. **EC2 → Launch instance**, name `lab55-web`.
2. AMI: **Amazon Linux 2023**. Type: **t3.micro** (or t2.micro, whichever says *Free tier eligible*).
3. Key pair: **Proceed without a key pair** (you'll use Session Manager).
4. Network: default VPC is fine. Security group: create one with **no inbound rules**.
5. **Advanced details → IAM instance profile:** `lab55-ec2-role`.
6. **Launch**, and wait for **2/2 status checks passed**.

✅ **Check:** select the instance → **Connect → Session Manager → Connect** opens a shell. You're on the box with **no open port and no key**, which is the 5.3 lesson in practice.

---

## Part 3 — Install and configure the CloudWatch agent

In the Session Manager shell:

```bash
sudo dnf install -y amazon-cloudwatch-agent

# a log file for our "app"
sudo touch /var/log/lab-app.log && sudo chmod 644 /var/log/lab-app.log
```

Create the agent config:

```bash
sudo tee /opt/aws/amazon-cloudwatch-agent/etc/config.json >/dev/null <<'EOF'
{
  "agent": { "metrics_collection_interval": 60 },
  "metrics": {
    "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
    "metrics_collected": {
      "mem":  { "measurement": ["mem_used_percent"] },
      "disk": { "measurement": ["used_percent"], "resources": ["/"] }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          { "file_path": "/var/log/lab-app.log",
            "log_group_name": "/lab55/app",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 1 }
        ]
      }
    }
  }
}
EOF
```

Start the agent with that config, then check it:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

✅ **Check (wait 3–5 minutes):** **CloudWatch → Metrics → All metrics** shows a **CWAgent** namespace with `mem_used_percent` and `disk_used_percent` for your instance. Compare it with the **EC2** namespace, which has CPU but no memory. That's the reason the agent exists.

> **Note on retention:** `"retention_in_days": 1` sets the log group's retention when the agent creates it. That's the lesson's cost point (the default is *never expire*) built into the config.

---

## Part 4 — Alarm on memory

1. **CloudWatch → Alarms → Create alarm → Select metric → CWAgent → InstanceId** → `mem_used_percent` for `lab55-web`.
2. Statistic **Average**, period **1 minute**.
3. Condition: **Greater than 50**. Under **Additional configuration**, set datapoints to alarm **1 out of 1** (lab only; in production you'd use something like 3 of 5).
4. Notification: **In alarm → `lab55-alerts`**.
5. Name `lab55-memory-high` → **Create alarm**.

Wait for the state to leave **Insufficient data** (about a minute). Then, in the Session Manager shell, use some memory for 5 minutes:

```bash
python3 -c "a = bytearray(400*1024*1024); import time; time.sleep(300)" &
free -m     # see 'used' jump
```

✅ **Check:** within a few minutes the alarm goes to **In alarm** and you get an email. When the Python process exits, it returns to **OK**.

---

## Part 5 — Metric filter: log lines → metric → alarm

Write some "errors" to the app log:

```bash
for i in $(seq 1 10); do echo "$(date -Is) ERROR payment failed order=$i" | sudo tee -a /var/log/lab-app.log >/dev/null; done
echo "$(date -Is) INFO checkout ok" | sudo tee -a /var/log/lab-app.log >/dev/null
```

1. **CloudWatch → Log groups → `/lab55/app`**. Open the stream and confirm the lines arrived (this is *off-box logging*: if the instance is wiped, the evidence survives).
2. **Metric filters → Create metric filter.** Pattern: `ERROR`. Click **Test pattern** to confirm it matches 10 lines and skips the INFO line.
3. Filter name `lab55-errors`; metric namespace `Lab55`; metric name `AppErrors`; metric value `1` → **Create**.
4. Select the new filter → **Create alarm**. Condition **Greater than or equal to 5**, period **1 minute**, 1 of 1 datapoints, notify `lab55-alerts`. Name it `lab55-app-errors`.
5. Run the error loop again (metric filters only count lines that arrive *after* the filter exists).

✅ **Check:** the `lab55-app-errors` alarm fires and you get an email.

---

## Part 6 — Logs Insights

**CloudWatch → Logs Insights**, select `/lab55/app`, and run:

```
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() as errors by bin(1m)
```

✅ **Check:** you see error counts grouped by minute. This is the *investigate* tool; the metric filter is the *alert* tool.

---

## Part 7 — EventBridge: react when the instance stops

1. **EventBridge → Rules → Create rule** (on the **default** event bus). Name `lab55-instance-stopped`, type **Rule with an event pattern**.
2. Event source **AWS events**. Use the pattern editor (**Custom pattern / JSON**):

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped"] }
}
```

3. Target: **SNS topic → `lab55-alerts`** → **Create rule**. (The console adds the topic permission that lets EventBridge publish to it.)
4. Stop the instance: **EC2 → `lab55-web` → Instance state → Stop**.

✅ **Check:** an email arrives with a JSON event showing `"state": "stopped"`. Nobody polled anything; the event pushed the alert. That's the difference between EventBridge and a CloudWatch alarm.

Start the instance again if you want to repeat any part.

---

## Part 8 (optional) — Alert on root sign-in

This is the design from your explain-it-back, built for real.

1. **EventBridge → Rules → Create rule** `lab55-root-signin`, with this pattern:

```json
{
  "detail-type": ["AWS Console Sign In via CloudTrail"],
  "detail": { "userIdentity": { "type": ["Root"] } }
}
```

2. Target: SNS `lab55-alerts`.
3. Sign out, sign in **as root**, then sign right back out and return to your admin user.

✅ **Check:** an email arrives within a few minutes.

> **If no email arrives:** sign-in events aren't always recorded in the Region you expect. Open **CloudTrail → Event history**, filter by event name `ConsoleLogin`, and note which Region recorded it. Create the same rule in that Region. Finding where an event actually lands is a real troubleshooting skill on the CloudOps exam.

---

## Cleanup (do all of it)

- [ ] **EC2:** terminate `lab55-web`; delete its security group
- [ ] **CloudWatch alarms:** delete `lab55-memory-high` and `lab55-app-errors`
- [ ] **CloudWatch Logs:** delete log group `/lab55/app` (this also removes the metric filter)
- [ ] **EventBridge:** delete `lab55-instance-stopped` (and `lab55-root-signin` if you made it)
- [ ] **SNS:** delete topic `lab55-alerts`
- [ ] **IAM:** delete role `lab55-ec2-role`
- [ ] Custom metrics (`CWAgent`, `Lab55`) can't be deleted; they stop costing once nothing sends data and expire on their own

---

## Verification checklist

- [ ] Memory appears under **CWAgent**, not under **EC2** (and you can explain why)
- [ ] The memory alarm went **OK → ALARM → OK**, with an email
- [ ] Log lines reached CloudWatch Logs, with 1-day retention
- [ ] The metric filter + alarm fired on `ERROR` lines
- [ ] Logs Insights counted errors per minute
- [ ] EventBridge emailed you when the instance stopped
- [ ] Everything above is cleaned up

## Reflect (answer in your own words)

1. Why did the instance need a **role** to send metrics, and what would go wrong with access keys instead?
2. What's the difference between how the **memory alarm** and the **instance-stopped rule** found out something happened?
3. You turned a log line into a metric. Name one *security* log pattern you'd do this for in production.
