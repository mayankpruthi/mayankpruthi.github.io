# Disaster Recovery in the Age of Ransomware: A Practical Guide

A few years ago, "disaster recovery" mostly meant surviving a data center fire or a region outage. Today the more likely disaster is a person with valid credentials.

Ransomware crews, compromised admin accounts, and malicious insiders all go after the same thing first: your backups. If they can delete or encrypt those, you have no way out except paying.

This post covers what a disaster recovery (DR) setup should look like when you assume the attacker is already inside your main environment. The examples use AWS, but every principle applies to Azure, GCP, or on-prem.

---

## Backup Is Not Disaster Recovery

These two terms get mixed up constantly.

| | Backup | Disaster Recovery |
|---|--------|-------------------|
| **What it is** | A copy of your data | A tested ability to bring the business back |
| **Question it answers** | "Do we still have the data?" | "How fast can we serve customers again?" |
| **Failure mode** | Backup exists but is corrupted, deleted, or unrestorable | Plan exists but nobody has ever run it |

Having backups is the first step. DR is the combination of backups, infrastructure, people, and a rehearsed process.

---

## Two Numbers That Drive Every Decision

Before choosing any tooling, agree on these with the business.

- **RPO (Recovery Point Objective):** How much data can you afford to lose? If RPO is 1 hour, you need a recovery point at least every hour.
- **RTO (Recovery Time Objective):** How long can you be down? If RTO is 4 hours, everything from decision to "customers can log in" must fit in 4 hours.

```
         Last good backup        Disaster          Service restored
  ───────────●────────────────────✖──────────────────────●────────▶ time
             │◀──────  RPO  ─────▶│◀───────  RTO  ───────▶│
             data you lose                  downtime you accept
```

Smaller numbers cost more. A system with a 5-minute RPO and 15-minute RTO needs continuous replication and standby infrastructure. A system with a 24-hour RPO and 8-hour RTO can run on nightly backups. Most companies tier their systems: payments get tight targets, internal wikis get loose ones.

---

## Four DR Strategies, From Cheap to Expensive

| Strategy | How it works | Typical RTO | Relative cost |
|----------|--------------|-------------|---------------|
| **Backup & restore** | Keep backups in another region/account. Rebuild everything on demand. | Hours to a day | $ |
| **Pilot light** | Core data is replicated and live. Compute is defined in code but switched off. | Tens of minutes to hours | $$ |
| **Warm standby** | A scaled-down copy of production is always running. Scale up on failover. | Minutes | $$$ |
| **Active-active** | Multiple regions serve live traffic at the same time. | Near zero | $$$$ |

Pick per system, not per company. For many services, backup & restore with good automation is enough, and that is where the seven practices below matter most.

---

## The 7 Practices That Make Backups Survive an Attack

### 1. Isolate the DR account from the main account

The most common mistake is keeping backups in the same account as production. If an attacker gets admin there, they can delete the backups in the same session.

Use a **separate cloud account** (AWS account, Azure subscription, GCP project) dedicated to backups:

```
┌─────────────────────────┐        ┌─────────────────────────┐
│   PRODUCTION ACCOUNT     │        │      DR / VAULT ACCOUNT  │
│                          │        │                          │
│  Databases, compute      │ copy   │  Backup vault            │
│  Daily operations        │───────▶│  No workloads            │
│  Many people have access │ (push  │  Very few people         │
│                          │  only) │  Separate login / SSO    │
└─────────────────────────┘        └─────────────────────────┘
        Blast radius A                    Blast radius B
```

What "isolated" means in practice:

- Its own root/owner credentials, stored offline or in a break-glass process.
- A separate identity setup. Do not federate it with the same identity provider group that administers production, or an attacker who owns your IdP owns both.
- No workloads running there. A quiet account is easy to monitor, because almost any activity is suspicious.
- Dedicated MFA, preferably hardware keys.

### 2. Keep access from the main account to the backups minimal

Isolation is useless if production can reach in and delete everything. The direction of trust should be **one-way: production pushes backups out, and cannot touch them afterward.**

The main account should be able to:

- Write a new backup copy into the vault.

The main account should **not** be able to:

- Delete or overwrite recovery points.
- Change retention rules.
- Change vault policies or encryption keys.
- Read backup contents (unless restore requires it, and then only through a controlled path).

Example vault policy in the DR account that allows the production account to copy in, and nothing else:

```hcl
resource "aws_backup_vault_policy" "dr_vault" {
  backup_vault_name = aws_backup_vault.dr.name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "AllowProdToCopyIn"
        Effect    = "Allow"
        Principal = { AWS = "arn:aws:iam::${var.prod_account_id}:root" }
        Action    = "backup:CopyIntoBackupVault"
        Resource  = "*"
      }
    ]
  })
}
```

Restores should be driven from the DR account by a small, named group of people, ideally with approval from a second person.

### 3. Test your DR every quarter

An untested backup is a hope, not a plan. Failures usually show up during the first real restore:

- The backup job has been failing silently for three months.
- The restore works but takes 14 hours instead of 2.
- The encryption key was deleted, or nobody can access it.
- The runbook references a person who left the company.
- The restored app cannot start because a dependency (DNS, secrets, config) was never backed up.

Run a DR test **every quarter**, and vary the scenario:

| Quarter | Scenario |
|---------|----------|
| Q1 | Restore a single database from the DR account into a clean environment. Validate the data. |
| Q2 | Simulate loss of the whole production account. Rebuild core services from code and backups. |
| Q3 | Simulate loss of the primary region. Fail over to the secondary region. |
| Q4 | Ransomware tabletop and live drill: assume production admin credentials are compromised. |

What to measure every time:

- **Actual RTO:** wall-clock time from "declare disaster" to "customer flow works."
- **Actual RPO:** how much data was missing after restore.
- **Surprises:** every manual step or undocumented dependency becomes a ticket.

Also run a lightweight daily check so you notice a broken backup in a day instead of a quarter:

```python
# check_backup_freshness.py
# Alert if the newest recovery point in the DR vault is older than expected.
from datetime import datetime, timedelta, timezone
import boto3

VAULT = "dr-vault"
MAX_AGE = timedelta(hours=26)  # daily backups + 2h slack

backup = boto3.client("backup", region_name="eu-west-1")
resp = backup.list_recovery_points_by_backup_vault(
    BackupVaultName=VAULT,
    ByCreatedAfter=datetime.now(timezone.utc) - timedelta(days=3),
)

points = resp["RecoveryPoints"]
if not points:
    raise SystemExit("ALERT: no recovery points in the last 3 days")

newest = max(p["CreationDate"] for p in points)
age = datetime.now(timezone.utc) - newest
if age > MAX_AGE:
    raise SystemExit(f"ALERT: newest recovery point is {age} old")
print(f"OK: newest recovery point is {age} old")
```

### 4. Encrypt everything, and use a separate key for the backup account

Encrypt snapshots and backups at rest, and encrypt data in transit when copying. But the less obvious rule is about **keys**:

> **The backup account must use its own encryption key, not the production key.**

Why this matters:

- If backups are encrypted with a production key and the attacker deletes or disables that key, every backup becomes unreadable. This is as bad as deleting the backups.
- If the same people administer both keys, one compromised identity affects both.

```
 PRODUCTION ACCOUNT                          DR ACCOUNT
 ┌───────────────────┐                      ┌───────────────────┐
 │  KMS key  (Key A)  │                      │  KMS key  (Key B)  │
 │  encrypts live data│                      │  encrypts backups  │
 └─────────┬─────────┘                      └─────────┬─────────┘
           │                                          │
   data encrypted with A ──── copy & re-encrypt ────▶ data encrypted with B
                                                      
 Delete Key A?  Backups are still readable with Key B.
```

Practical notes:

- Use customer-managed keys in the DR account. Default provider-managed keys usually cannot be shared across accounts.
- Turn on automatic key rotation.
- The production account may need a narrow permission on the DR key to write a copy. Grant only that, never decrypt or key administration. Check your provider's documentation for the exact actions required.
- Protect the key from deletion: use a long deletion waiting period and alert on any schedule-deletion event.
- Document who can administer the key and how to recover access. A key nobody can use is the same as no backup.

### 5. Store backups in a different region

Accounts protect you from people. Regions protect you from geography and large-scale provider incidents. You need both.

```
   Region A (primary)                Region B (DR)
 ┌──────────────────┐             ┌──────────────────┐
 │ Production       │             │ DR vault         │
 │ workloads        │────copy────▶│ (separate account│
 │                  │             │  and key)        │
 └──────────────────┘             └──────────────────┘
```

Choose the secondary region with care:

- **Far enough** that a regional event (power, network, natural disaster) does not hit both. Not just a neighboring availability zone.
- **Legally allowed.** If you handle regulated data (GDPR, data residency rules), check that the second region is permitted.
- **Capable.** Confirm the region offers the services you need to rebuild. Newer services sometimes launch in fewer regions.
- **Not your only plan for compute.** Having data in Region B does not help if you cannot launch servers there. Keep infrastructure as code (Terraform, CloudFormation) so you can build in Region B quickly, and check your service quotas there in advance.

### 6. Keep multiple point-in-time recovery points

A single "latest backup" is dangerous. If an attacker corrupts data slowly, or deletes a snapshot, or if bad data was written two days ago and nobody noticed, the latest backup contains the problem.

Keep **many point-in-time recovery points**, so you can go back to a moment before the incident:

```
Time ────────────────────────────────────────────────────────▶

 ●  ●  ●  ●  ●  ●  ●  ●       ●        ●        ●      ●
 daily (last 14)               weekly   monthly       yearly
                               (12)     (12)          (n)

      Attack starts ─────────▶ detected 9 days later
                  ▲
        Restore from here (clean point before the attack)
```

This protects against several things:

- **Someone deletes a snapshot.** Older recovery points still exist.
- **Silent corruption or slow-burn compromise.** Attackers often sit in an environment for days or weeks before triggering ransomware. Your retention window must be longer than your realistic detection time.
- **Human error.** A bad migration or accidental delete is noticed a week later.

Make these recovery points **immutable** where you can. Immutability (sometimes called WORM: write once, read many) means that even an administrator cannot delete a recovery point before its retention date:

```hcl
resource "aws_backup_vault" "dr" {
  name        = "dr-vault"
  kms_key_arn = aws_kms_key.dr_backup.arn
}

# Compliance-style lock: after the cooling-off period, nobody can
# remove the lock or shorten retention, not even the account owner.
resource "aws_backup_vault_lock_configuration" "dr" {
  backup_vault_name   = aws_backup_vault.dr.name
  min_retention_days  = 14
  max_retention_days  = 365
  changeable_for_days = 3   # cooling-off period, then the lock is permanent
}
```

Be careful here: once the lock becomes permanent, mistakes are also permanent. Test the configuration in a non-critical account first.

Equivalent features exist elsewhere: S3 Object Lock, Azure immutable blob storage, GCP Bucket Lock.

### 7. Define retention that matches your policy

There is no universal retention number. Decide based on three inputs:

1. **Detection time:** How long until you would realistically notice a compromise? Retention must exceed this.
2. **Compliance:** Some regulations require keeping certain data for years, others require deleting it after a set time.
3. **Cost:** Older recovery points are cheaper if you use cold storage tiers.

A common tiered pattern (often called grandfather-father-son):

| Tier | Frequency | Keep for | Purpose |
|------|-----------|----------|---------|
| Daily | Every day | 14 to 35 days | Recent mistakes, quick rollback |
| Weekly | Every week | 8 to 12 weeks | Mid-term recovery, slower-to-detect issues |
| Monthly | Every month | 12 months | Audit, long-tail corruption |
| Yearly | Every year | Per compliance | Legal and regulatory needs |

Example plan with a cross-region, cross-account copy:

```hcl
resource "aws_backup_plan" "prod" {
  name = "prod-backup-plan"

  rule {
    rule_name         = "daily"
    target_vault_name = aws_backup_vault.local.name
    schedule          = "cron(0 2 * * ? *)"

    lifecycle {
      delete_after = 35
    }

    # Push a copy to the isolated DR vault in another region
    copy_action {
      destination_vault_arn = var.dr_vault_arn   # DR account, DR region
      lifecycle {
        delete_after = 90
      }
    }
  }
}
```

Write retention into a short written policy that the business, security, and engineering teams agree on. Review it once a year.

---

## What Else to Consider

The seven practices cover the data. A real recovery needs more than data.

### Back up more than databases

- **Infrastructure as code** (Terraform state, CloudFormation, Helm charts). Store the code in a separate system from the one it deploys.
- **Secrets and certificates.** Without them, a restored app cannot connect to anything. Store them in a way that survives loss of the primary account.
- **Configuration and DNS.** Know how traffic gets pointed to the recovery environment, and who can change DNS.
- **Container images and artifacts.** If your registry is in the lost account, you cannot deploy.
- **Identity and access setup.** Be able to recreate the roles needed during recovery.

### Plan for the "clean room"

After ransomware, you cannot trust the old environment. Restore into a **fresh, clean account or network**, rotate credentials, and only then reconnect. Restoring into the compromised environment can hand the attacker a second chance.

### Detect attacks on your backups early

Alert on these events, and send the alerts somewhere an attacker in production cannot silence:

- Backup job failures or missed schedules.
- Deletion attempts on recovery points or vaults.
- Changes to vault policies, lock settings, or retention.
- Scheduled deletion of an encryption key.
- Console or API logins to the DR account.

Keep audit logs (CloudTrail or equivalent) for the DR account in a separate, locked-down log archive.

### Write the runbook, then make it boring

A good runbook is a short, step-by-step document that someone can follow at 3 a.m. under stress:

```
1. Declare incident        Who can declare a disaster? How?
2. Assemble the team       On-call list, backup contacts, communication channel
                           (not hosted on the infrastructure that is down)
3. Assess                  What is lost? Which RPO/RTO tier applies?
4. Contain                 Revoke compromised credentials. Isolate affected systems.
5. Restore                 Order matters: identity → network → data stores → apps
6. Validate                Data integrity checks. Smoke tests. Customer flow tests.
7. Cut over                DNS / traffic switch. Monitor closely.
8. Communicate             Status page, customers, regulators if required
9. Review                  Blameless post-incident review. Update the runbook.
```

Decide the **restore order** in advance. Dependencies matter: databases before apps, identity before everything.

### Know your people and communication plan

Technology is half of recovery. Define who is the incident commander, who talks to customers, and how the team communicates if Slack, email, or your SSO are down. Keep a printed or offline copy of the key contacts and the runbook.

---

## A Quick Self-Assessment

Answer honestly. Every "no" is a gap.

| Question | Yes / No |
|----------|----------|
| Are backups stored in a different account from production? | |
| Can a production admin delete the backups? (should be **no**) | |
| Are backups encrypted with a key that production cannot disable or delete? | |
| Is there a copy in a different region? | |
| Do we have multiple point-in-time recovery points, not just the latest? | |
| Are recovery points immutable for at least the detection window? | |
| Do we know our RPO and RTO per system, and have we measured them? | |
| Did we run a restore test in the last 90 days? | |
| Can we rebuild the infrastructure from code in the DR region? | |
| Do we get alerted when a backup fails or a deletion is attempted? | |
| Is the runbook current, and has someone other than its author followed it? | |

---

## Common Mistakes

- **Backups in the same account as production.** One compromised admin ends the game.
- **Same encryption key for everything.** Losing the key means losing every copy.
- **Only one backup copy.** Corruption or deletion of that copy leaves you with nothing.
- **Never restoring.** Backups that have never been restored have unknown quality.
- **Retention shorter than detection time.** By the time you notice, every clean copy has aged out.
- **Assuming the cloud provider handles it.** Under the shared responsibility model, the provider keeps the platform running. Protecting your data from deletion, corruption, and misuse is your job.
- **No plan for compute and people.** Data without servers, quotas, and a trained team still means downtime.

---

## TL;DR

> Assume an attacker will get admin access to your main environment, and design so that they still cannot destroy your recovery path.
>
> 1. Keep backups in an **isolated account**.
> 2. Allow **minimal, one-way access** from production to the backups.
> 3. **Test restores every quarter**, and measure real RTO and RPO.
> 4. **Encrypt everything**, and use a **separate key** in the backup account.
> 5. Store a copy in a **different region**.
> 6. Keep **multiple point-in-time recovery points**, and make them immutable.
> 7. Set **retention** from your detection time, compliance needs, and budget.
>
> A disaster recovery plan is only real after you have restored from it.

---

*Follow for more practical infrastructure and reliability guides.*
