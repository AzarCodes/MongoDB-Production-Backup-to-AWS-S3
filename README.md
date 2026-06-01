# mongodb-s3-backup

A production-grade solution for backing up a MongoDB database directly to Amazon S3 — with no local disk usage, native archive format, encryption, versioning, and automated lifecycle management.

---

## Overview

This project automates MongoDB backups by streaming dump data directly to S3 using a pipe — no temporary files, no local storage required.

**Key features:**

- Streams `mongodump` output directly to S3 via pipe
- Uses MongoDB's native `.archive.gz` format
- Zero local disk usage
- Daily scheduled backups via cron
- S3 versioning + AES-256 encryption
- Automated storage tiering via lifecycle policy
- Supports single-database (prod) and multi-database (dev/UAT) modes

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│  VPS · Ubuntu                                   │
│                                                 │
│  ┌──────────┐        ┌─────────────────────┐   │
│  │ MongoDB  │──────▶ │ mongodump           │   │
│  │ (single  │        │ --archive --gzip    │   │
│  │   DB)    │        └──────────┬──────────┘   │
│  └──────────┘                   │               │
└────────────────────────────────┼────────────────┘
                    pipe (no disk write)
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   aws s3 cp -          │
                    │   (stream upload)      │
                    └────────────┬───────────┘
                                 │
                    ┌────────────▼───────────┐
                    │       S3 Bucket        │
                    │  ┌──────────────────┐  │
                    │  │ STANDARD         │  │  0–30 days
                    │  ├──────────────────┤  │
                    │  │ STANDARD_IA      │  │  30–90 days
                    │  ├──────────────────┤  │
                    │  │ GLACIER          │  │  90–180 days
                    │  ├──────────────────┤  │
                    │  │ DEEP_ARCHIVE     │  │  180+ days
                    │  └──────────────────┘  │
                    │  AES-256 · Versioned   │
                    └────────────────────────┘

         Cron (3:00 AM daily) ──▶ triggers backup
         Restore: S3 ──stream──▶ mongorestore
```

---

## Backup Modes

| Mode | Use Case | Scope |
|------|----------|-------|
| Production | Single known DB | One database |
| Dev / UAT | Dynamic environments | All databases |

---

## Setup Guide

### 1. Install AWS CLI

```bash
sudo apt update
sudo apt install snapd -y
sudo systemctl enable --now snapd
sudo snap install aws-cli --classic
aws --version
```

### 2. Configure AWS CLI

```bash
aws configure
```

Enter your AWS Access Key, Secret, region, and output format. Then secure the credentials file:

```bash
chmod 600 ~/.aws/credentials
```

### 3. Create S3 Bucket

```bash
aws s3 mb s3://<your-bucket-name> --region <your-region>
```

### 4. Enable Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket <your-bucket-name> \
  --versioning-configuration Status=Enabled
```

### 5. Enable Encryption

```bash
aws s3api put-bucket-encryption \
  --bucket <your-bucket-name> \
  --server-side-encryption-configuration '{
    "Rules":[{
      "ApplyServerSideEncryptionByDefault":{
        "SSEAlgorithm":"AES256"
      }
    }]
  }'
```

### 6. Add Lifecycle Policy

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket <your-bucket-name> \
  --lifecycle-configuration '{
    "Rules":[{
      "ID":"mongodb-retention",
      "Status":"Enabled",
      "Filter":{},
      "Transitions":[
        {"Days":30,"StorageClass":"STANDARD_IA"},
        {"Days":90,"StorageClass":"GLACIER"},
        {"Days":180,"StorageClass":"DEEP_ARCHIVE"}
      ]
    }]
  }'
```

### 7. Test S3 Access

```bash
echo "test" | aws s3 cp - s3://<your-bucket-name>/test.txt
```

---

## Environment Configuration

### Production (single database)

```bash
sudo nano /etc/mongodb_prod.env
```

```env
MONGO_URI="mongodb://<user>:<pass>@<host>:<port>/<dbname>?authSource=admin"
DATABASE="<dbname>"
```

### Dev / UAT (all databases)

```bash
sudo nano /etc/mongodb_dev.env
```

```env
MONGO_PARENT_URI="mongodb://<user>:<pass>@<host>:<port>/admin"
```

Secure both files:

```bash
sudo chmod 600 /etc/mongodb_prod.env
sudo chmod 600 /etc/mongodb_dev.env
```

> ⚠️ `authMechanism=DEFAULT` is **not supported** by `mongodump`. Do not include it in the URI.

---

## Backup Scripts

### Production — Single Database

File: `/usr/local/bin/mongodb_prod_backup.sh`

```bash
#!/bin/bash
set -eo pipefail
source /etc/mongodb_prod.env

DATE=$(date +%F)
HOST=$(hostname)
BUCKET="<your-prod-bucket>"

# Set to ~120% of your actual DB size in bytes
EXPECTED_SIZE=16106127360

echo "[$(date)] Starting MongoDB backup stream to S3..."

mongodump \
  --uri="$MONGO_URI" \
  --archive \
  --gzip \
| aws s3 cp - "s3://$BUCKET/$DATABASE/$HOST/$DATE.archive.gz" \
  --expected-size $EXPECTED_SIZE

echo "[$(date)] Backup completed successfully."
```

```bash
sudo chmod +x /usr/local/bin/mongodb_prod_backup.sh
```

### Dev / UAT — All Databases

File: `/usr/local/bin/mongodb_dev_backup.sh`

```bash
#!/bin/bash
set -e
source /etc/mongodb_dev.env

DATE=$(date +%F)
HOST=$(hostname)
BUCKET="<your-dev-bucket>"

mongodump \
  --uri="$MONGO_PARENT_URI" \
  --archive \
  --gzip \
| aws s3 cp - s3://$BUCKET/all-dbs/$HOST/$DATE.archive.gz
```

```bash
sudo chmod +x /usr/local/bin/mongodb_dev_backup.sh
```

---

## Manual Test (Recommended Before Scheduling)

```bash
/usr/local/bin/mongodb_prod_backup.sh
```

Then verify the file appears in your S3 bucket.

---

## Cron Schedule (Daily at 3:00 AM)

```bash
crontab -e
```

```cron
0 3 * * * /usr/local/bin/mongodb_prod_backup.sh >> /var/log/mongodb_prod_backup.log 2>&1
```

---

## Restore Procedures

### Restore to same server

```bash
aws s3 cp s3://<bucket>/<db>/<hostname>/YYYY-MM-DD.archive.gz - \
| mongorestore --archive --gzip --drop
```

### Restore all databases (Dev / UAT)

```bash
aws s3 cp s3://<dev-bucket>/all-dbs/<hostname>/YYYY-MM-DD.archive.gz - \
| mongorestore --archive --gzip
```

### Restore to a new / DR server

```bash
aws s3 cp s3://<bucket>/<db>/<hostname>/YYYY-MM-DD.archive.gz - \
| mongorestore \
  --uri="mongodb://<user>:<pass>@<new-host>:<port>/<dbname>?authSource=admin" \
  --archive --gzip --drop
```

---

## S3 Folder Structure

```
s3://<bucket>/
└── <database-name>/
    └── <hostname>/
        ├── 2025-01-01.archive.gz
        ├── 2025-01-02.archive.gz
        └── ...
```

---

## Requirements

- Ubuntu (or any Debian-based Linux)
- `mongodump` / `mongorestore` (MongoDB Database Tools)
- AWS CLI v2
- IAM user/role with `s3:PutObject`, `s3:GetObject`, `s3:ListBucket` permissions

---

## Security Notes

- Store credentials in `/etc/` env files with `chmod 600`
- Never commit credentials to version control
- Use IAM roles instead of access keys where possible (e.g., on EC2)
- Bucket versioning ensures recovery from accidental deletion or overwrites
