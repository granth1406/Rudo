<div align="center">

# 🕵️ Rudo

### Monitor the web. Detect what changed.

A powerful web monitoring platform that tracks websites, webpages, content, elements, and links, detects meaningful changes, and keeps users informed.

[![Status](https://img.shields.io/badge/Status-In%20Development-orange)]()
[![Frontend](https://img.shields.io/badge/Frontend-React-blue)]()
[![Backend](https://img.shields.io/badge/Backend-Node.js-green)]()
[![Database](https://img.shields.io/badge/Database-MongoDB-success)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

</div>

---

## 🚀 What is Rudo?

**Rudo** is a full-stack web monitoring platform designed to continuously track websites and detect meaningful changes.

Instead of manually checking websites again and again, Rudo monitors them automatically.

Track:

- 🌐 **Entire Websites**
- 📄 **Specific Webpages**
- 📦 **Sections & Content**
- 🎯 **Specific Elements & Values**
- 🔗 **Links & Website Structure**

When something changes, Rudo detects it, compares it with previous versions, determines its importance, and notifies the user.

---

# ✨ Features

## 🔍 Flexible Monitoring

Monitor exactly what matters.

- 🌐 Entire websites
- 📄 Individual webpages
- 📦 Specific sections or content
- 🎯 Specific elements or values
- 🔗 Links and link changes
- 🗂️ Parent monitors and sub-monitors
- ⚡ Multiple websites monitored concurrently

```text
Rudo
│
├── Apple
│   ├── iPhone Pricing
│   ├── Careers
│   └── Security Advisories
│
└── University
    ├── Notices
    ├── Admissions
    └── Results
```

## 🕷️ Crawling & Website Discovery

```md
## 🕷️ Crawling & Website Discovery

Rudo can crawl websites and discover new pages automatically.

- Static webpage crawling
- JavaScript-rendered webpage support
- Internal webpage discovery
- Same-domain restrictions
- Configurable crawl depth
- Maximum page limits
- Include/exclude URL patterns
- Duplicate URL prevention
- Rate limiting
- Redirect handling
- Retry failed requests
- Timeout handling

---

## 🔄 Change Detection

Rudo detects meaningful differences between website versions.

### Supported Change Types

- ➕ Content added
- ➖ Content removed
- ✏️ Content modified
- 🔗 Links added
- 🔗 Links removed
- 🔄 Links modified
- 🆕 New webpages discovered
- ❌ Webpages unavailable
- ❤️ Website health changes

```text
Previous Snapshot
        │
        ▼
   Compare
        │
        ▼
Current Snapshot
        │
        ▼
 Change Detection


## 🧹 Meaningful Change Filtering

```md
## 🧹 Meaningful Change Filtering

Not every change deserves a notification.

Rudo filters unnecessary differences such as:

- Extra whitespace
- Formatting changes
- Duplicate content
- Tracking parameters
- Dynamic content
- User-configured ignored sections

Example:

```text
"Price: ₹69,999"

        ≠

"Price:      ₹69,999"

No meaningful change detected


## 📸 Snapshots & Version History

```md
## 📸 Snapshots & Version History

Every monitored resource can maintain historical versions.

- Store scraped snapshots
- Normalize data before comparison
- Content hashing
- Version history
- Before/after comparison
- User-flagged important snapshots
- Automatic snapshot retention and cleanup

```text
Monitor
│
├── Snapshot #1
├── Snapshot #2
├── Snapshot #3 ⭐ Important
└── Snapshot #4



## 🔔 Smart Notifications

```md
## 🔔 Smart Notifications

Create custom notification rules.

Examples:

- Notify on **any change**
- Notify when a **price drops**
- Notify when a **price increases**
- Notify when a value reaches a condition
- Notify when **new content appears**
- Notify when content is removed

### Notification Channels

| Channel | Support |
|---|---|
| 🔔 In-App | ✅ |
| 📧 Email | ✅ |
| 📱 Browser Push | ✅ |
| 🔗 Webhooks | ✅ |

---


## ⚙️ Automated Monitoring

Rudo can automatically monitor websites on custom schedules.

- ▶️ Manual **Check Now**
- ⏱️ Custom monitoring frequency
- 🔄 Independent schedules
- ⏸️ Pause monitoring
- ▶️ Resume monitoring
- ⚡ Controlled concurrent processing

```text
Monitor A → Every 15 minutes
Monitor B → Every 1 hour
Monitor C → Every day
