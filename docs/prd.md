# Telegram Userbot SaaS Platform

Version: 2.0

---

# 1. Overview

Platform Telegram Userbot berbasis Python yang memungkinkan user mengelola satu atau lebih akun Telegram asli melalui panel Telegram Bot.

Sistem mendukung:

* Multi User
* Multi Telegram Account
* Subscription System
* QRIS Payment
* Auto Reply
* Broadcast Group
* Broadcast PM
* Scheduled Message
* Forward Clean
* Watermark Media
* Queue Worker
* Admin Dashboard

Target:

* SaaS Subscription
* Multi Tenant
* Self Hosted VPS
* Scalable hingga ratusan akun Telegram

---

# 2. Tech Stack

## Language

* Python 3.11+

## Telegram Control Panel

* Aiogram 3.x

## Telegram Userbot Engine

* Telethon

## Database

* PostgreSQL

## ORM

* SQLAlchemy Async

## Migration

* Alembic

## Scheduler

* APScheduler

## Cache & Lock

* Redis

## HTTP Client

* HTTPX

## Media Processing

* Pillow

## QRIS Generator

* qrcode

## Security

* Cryptography (Fernet)

## Validation

* Pydantic

## Retry Handler

* Tenacity

## Deployment

* Ubuntu VPS
* Systemd

---

# 3. Required Libraries

requirements.txt

```txt
aiogram>=3.20

telethon>=1.42

sqlalchemy>=2.0
asyncpg>=0.30
alembic>=1.16

apscheduler>=3.11

redis>=6.2

httpx>=0.28

cryptography>=45.0

pydantic>=2.11

python-dotenv>=1.1

pillow>=11.2

qrcode[pil]>=8.2

tenacity>=9.1

orjson>=3.11

uvloop>=0.22
```

Install:

```bash
pip install -r requirements.txt
```

---

# 4. User Roles

## Admin

Permissions:

* Manage Users
* Manage Plans
* Manage Payments
* View Statistics
* Suspend Users
* Manage Accounts

## User

Permissions:

* Manage Own Accounts
* Create Broadcast
* Create Auto Reply
* Buy Subscription
* Manage Settings
* View Logs

---

# 5. Subscription System

## Plans

### Free

* 1 Account
* 1 Broadcast Job

### Basic

* 3 Accounts
* 20 Broadcast Jobs

### Pro

* 10 Accounts
* Unlimited Jobs

### Enterprise

* Custom Limit

---

# 6. Payment System

Provider:

* Pakasir

Methods:

* QRIS
* E-Wallet
* Virtual Account

---

## Payment Flow

User Select Plan
↓
Create Invoice
↓
Payment Gateway Generate QRIS String
↓
Generate QR Image
↓
Send QR Image to User
↓
User Pays
↓
Webhook Received
↓
Validate Signature
↓
Activate Subscription

---

## QRIS Generation

Library:

```python
qrcode
```

Generate QR from QRIS string:

```python
qrcode.make(qris_string)
```

---

# 7. Account Management

Features:

* Add Telegram Account
* Login via OTP
* Login via 2FA
* Delete Account
* Disable Account
* Enable Account
* Edit Profile

Stored Information:

* Phone Number
* Username
* Name
* Session
* Status
* Last Connected

---

## Session Security

Telethon Session:

* Encrypted using Fernet
* Stored in Database
* Never stored as plaintext

---

# 8. Userbot Features

## Auto Reply

Match Types:

* exact
* contains
* startswith
* endswith
* regex

Response Types:

* Text
* Image
* Video
* File

---

## Broadcast Group

Features:

* Single Group
* Multi Group
* Scheduled
* Recurring

Options:

* Fixed Delay
* Random Delay

---

## Broadcast PM

Features:

* Username Target
* User ID Target
* Retry Failed
* Resume Progress

---

## Scheduled Message

Examples:

* Daily
* Weekly
* Monthly
* One Time

---

## Forward Clean

Support:

* Text
* Photo
* Video
* Document

Uses Copy Message method.

---

## Media Support

Supported:

* Image
* Video
* Audio
* GIF
* File

---

## Watermark

Positions:

* Top Left
* Top Right
* Bottom Left
* Bottom Right
* Center

---

## Profile Manager

Edit:

* First Name
* Last Name
* Bio
* Profile Picture

---

# 9. Multi Account System

One User

can own

Multiple Telegram Accounts

Example:

User
├── Account 1
├── Account 2
├── Account 3

Limit follows Subscription Plan.

---

# 10. Client Pool Architecture

Purpose:

Reduce RAM Usage.

Flow:

Client Pool
↓
Load Client On Demand
↓
Keep Active
↓
Unload Idle Client

Benefits:

* Lower RAM
* Faster Startup
* Better Scalability

---

# 11. Task Queue System

All actions become tasks.

Supported Tasks:

* Broadcast
* PM
* Auto Reply
* Schedule

Flow:

Scheduler
↓
Queue
↓
Worker
↓
Telethon Client

Statuses:

* Pending
* Processing
* Success
* Failed
* Retry

---

# 12. Anti Spam Protection

Per Account:

* Random Delay Min
* Random Delay Max

Example:

8–15 Seconds

instead of fixed delay.

---

## Flood Wait Handler

If Telegram returns:

FloodWaitError

System:

Pause
↓
Wait
↓
Continue

Automatically.

---

## Rate Limiter

Per Account:

* Hourly Limit
* Daily Limit

Example:

20 Messages / Hour

100 Messages / Day

---

# 13. Database Schema

## users

```sql
id
telegram_id
username
role
created_at
```

---

## plans

```sql
id
name
price
duration_days
max_accounts
max_broadcast_jobs
```

---

## subscriptions

```sql
id
user_id
plan_id
start_at
expired_at
status
```

---

## payments

```sql
id
user_id
invoice_id
amount
status
paid_at
created_at
```

---

## accounts

```sql
id
user_id
phone
username

encrypted_session

is_active
is_authorized
is_banned

last_connected_at
last_error

created_at
```

---

## triggers

```sql
id
account_id
keyword
match_type

response_text
media_path

is_active
```

---

## broadcast_jobs

```sql
id
account_id

message
media_path

targets

schedule_time

status
```

---

## tasks

```sql
id
account_id

type
payload

status

retry_count

created_at
```

---

## settings

```sql
id
account_id

watermark_text
watermark_position

delay_min
delay_max

auto_reply_enabled
```

---

## logs

```sql
id

user_id
account_id

action

entity_type
entity_id

detail

created_at
```

---

# 14. Telegram Bot UI

Main Menu

```text
🤖 Userbot Manager

👤 Accounts
📢 Broadcast

🔁 Auto Reply
📨 PM Broadcast

📅 Scheduler
⚙️ Settings

💳 Subscription
📋 Logs
```

---

## Accounts Menu

* Add Account
* List Accounts
* Manage Account

---

## Broadcast Menu

* Create Broadcast
* View Jobs
* Job History

---

## Auto Reply Menu

* Add Trigger
* Edit Trigger
* Delete Trigger

---

## Subscription Menu

* View Plans
* Upgrade Plan
* Payment History

---

## Admin Menu

* Users
* Plans
* Payments
* Statistics

---

# 15. Logging System

Track:

* Login
* Logout
* Broadcast
* PM
* Auto Reply
* Payments
* Errors

Levels:

* INFO
* WARNING
* ERROR

---

# 16. Backup System

Automatic Backup:

* Database
* Session Data

Schedule:

* Daily
* Weekly

Retention:

* 30 Days

---

# 17. Security

Implemented:

* Fernet Encryption
* Environment Variables
* Webhook Signature Validation
* Anti Duplicate Payment
* Permission Validation
* Input Validation
* Session Protection

---

# 18. Project Structure

```text
src/

├── bot/
│   ├── handlers/
│   ├── keyboards/
│   ├── middlewares/
│   ├── filters/
│   └── states/
│
├── services/
│   ├── telegram/
│   ├── payment/
│   ├── subscription/
│   ├── scheduler/
│   ├── broadcast/
│   └── account/
│
├── userbot/
│   ├── manager.py
│   ├── client_pool.py
│   ├── event_handlers.py
│   └── account_service.py
│
├── workers/
│
├── database/
│   ├── models/
│   ├── repositories/
│   ├── migrations/
│   └── session.py
│
├── utils/
│
├── config/
│
└── main.py
```

---

# 19. Development Roadmap

## Phase 1

* Database
* User Management
* Subscription
* Payment

## Phase 2

* Account Login
* Telethon Manager
* Client Pool

## Phase 3

* Broadcast
* PM Broadcast
* Queue Worker

## Phase 4

* Auto Reply
* Scheduler
* Watermark

## Phase 5

* Admin Panel
* Logs
* Backup

## Phase 6

* Optimization
* Monitoring
* Production Release

