<div align="center">

# 🕵️ Rudo

### Monitor the web. Detect what changed.

A powerful web monitoring platform that tracks websites, webpages, content, elements, and links, detects meaningful changes, and keeps users informed.

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Frontend](https://img.shields.io/badge/Frontend-React-blue)
![Backend](https://img.shields.io/badge/Backend-Node.js-green)
![Database](https://img.shields.io/badge/Database-MongoDB-success)
![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

---

## 🚀 What is Rudo?

**Rudo** is a full-stack web monitoring platform designed to continuously track websites and detect meaningful changes.

Instead of manually checking websites again and again, Rudo monitors them automatically.

### Track:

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

---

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
```

---

## 🧹 Meaningful Change Filtering

Not every change deserves a notification.

Rudo filters unnecessary differences such as:

- Extra whitespace
- Formatting changes
- Duplicate content
- Tracking parameters
- Dynamic content
- User-configured ignored sections

### Example

```text
"Price: ₹69,999"

        ≠

"Price:      ₹69,999"
```

After normalization:

```text
No meaningful change detected
```

---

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
```

---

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
```

---

## 📊 Dashboard & Analytics

A central dashboard for monitoring everything.

- Monitor overview
- Active monitors
- Paused monitors
- Failed monitors
- Recent changes
- Recent activity
- Failed crawls
- Last checked
- Last changed
- Search
- Filtering
- Sorting
- User-friendly analytics

> Advanced analytics are planned for future versions.

---

## ❤️ Website Health Monitoring

Rudo monitors more than just content.

Track:

- 🟢 Online / 🔴 Offline status
- HTTP status codes
- Response time
- SSL certificate information
- Timeouts
- Failure history

---

## 👤 Authentication & Users

- User registration
- Login and logout
- Secure authentication
- Protected routes
- User-owned monitors
- User-owned data
- Notification preferences
- Default monitoring settings
- Theme preferences
- Timezone settings

---

## 📋 Monitor Templates

Quickly create monitors using predefined configurations.

- 💰 Price Tracker
- 💼 Job Tracker
- 📰 News Tracker
- 🛡️ Security Advisory Tracker
- 📈 Competitor Monitor
- ⚙️ Custom Monitor

---

## 📜 Activity Logs

Track important events across the platform.

- Monitor created
- Monitor updated
- Monitor paused or resumed
- Crawl started
- Crawl completed
- Crawl failed
- Change detected
- Notification delivered
- Important snapshot flagged
- Settings updated

---

# 🏗️ System Architecture

```text
┌──────────────────────────────┐
│                              │
│          RUDO PWA            │
│       React + Vite           │
│                              │
└──────────────┬───────────────┘
               │
            REST API
               │
               ▼
┌──────────────────────────────┐
│                              │
│       Node.js + Express      │
│                              │
└──────────────┬───────────────┘
               │
      ┌────────┼────────┐
      │        │        │
      ▼        ▼        ▼
 Scheduler    Queue    Auth
      │        │
      └────────▼────────┘
               │
               ▼
         Crawl Workers
               │
               ▼
            Crawler
               │
               ▼
            Scraper
               │
               ▼
           Normalizer
               │
               ▼
           Snapshots
               │
               ▼
       Comparison Engine
               │
               ▼
       Change Detection
               │
               ▼
      Filter & Priority
               │
               ▼
        Notifications
               │
               ▼
            MongoDB
```

---

# 🔄 Monitoring Pipeline

```text
Create Monitor
      │
      ▼
Scheduled Check / Manual Check
      │
      ▼
Job Queue
      │
      ▼
Controlled Concurrent Processing
      │
      ▼
Crawl
      │
      ▼
Scrape
      │
      ▼
Normalize
      │
      ▼
Store Snapshot
      │
      ▼
Compare Previous Snapshot
      │
      ▼
Detect Changes
      │
      ▼
Filter Insignificant Changes
      │
      ▼
Assign Priority
      │
      ▼
Apply Notification Rules
      │
      ▼
Notify User
```

---

# 🗂️ Database Architecture

## Core Collections

```text
users
monitors
snapshots
changes
notifications
crawlLogs
healthRecords
activityLogs
monitorTemplates
```

## Monitor Hierarchy

Rudo uses a single `monitors` collection with self-referencing relationships.

```text
User
│
├── Monitor
│   │
│   ├── Sub-Monitor
│   ├── Sub-Monitor
│   └── Sub-Monitor
│
└── Monitor
    │
    ├── Sub-Monitor
    └── Sub-Monitor
```

### Parent Monitor

```js
parentId: null
```

### Sub-Monitor

```js
parentId: "parent-monitor-id"
```

---

# 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| 🎨 Frontend | React + Vite |
| 💅 Styling | Tailwind CSS |
| ⚙️ Backend | Node.js + Express.js |
| 🗄️ Database | MongoDB + Mongoose |
| 🕷️ Static Scraping | Cheerio |
| 🌐 Dynamic Scraping | Puppeteer |
| 🔐 Authentication | JWT + Refresh Tokens |
| 📱 Platform | Progressive Web App |

---

# 📁 Backend Structure

```text
server/
│
├── config/
│
├── controllers/
│   ├── auth.controller.js
│   ├── user.controller.js
│   ├── monitor.controller.js
│   ├── snapshot.controller.js
│   ├── change.controller.js
│   ├── notification.controller.js
│   ├── health.controller.js
│   ├── analytics.controller.js
│   └── template.controller.js
│
├── models/
│   ├── User.js
│   ├── Monitor.js
│   ├── Snapshot.js
│   ├── Change.js
│   ├── Notification.js
│   ├── CrawlLog.js
│   ├── HealthRecord.js
│   ├── ActivityLog.js
│   └── MonitorTemplate.js
│
├── routes/
├── services/
├── jobs/
├── queues/
├── middleware/
├── utils/
│
├── app.js
└── server.js
```

### Application Flow

```text
Routes
   │
   ▼
Controllers
   │
   ▼
Services
   │
   ▼
Models
   │
   ▼
MongoDB
```

---

# 🧠 Design Philosophy

Rudo is primarily a **software engineering project**.

The system is built around:

- Web crawling
- Web scraping
- Data normalization
- Snapshot storage
- Content hashing
- Version comparison
- Rule-based change detection
- Meaningful change filtering
- Priority scoring
- Queues
- Controlled concurrency
- Scheduling
- Notification systems

> **No AI is currently used in Rudo.**

The core platform works entirely through traditional software engineering.

---

# 📱 Platform Support

Rudo is designed as a responsive Progressive Web App.

```text
              RUDO PWA
                 │
        ┌────────┼────────┐
        │        │        │
        ▼        ▼        ▼
     Desktop   Android    iOS
     Browser   Browser   Browser
```

---

# 🚧 Future Scope

Planned for future versions:

- Advanced analytics
- Import and export monitor configurations
- Additional monitoring templates
- More notification integrations
- Optional AI-powered change summaries, if genuinely useful

---

<div align="center">

## 📌 Project Status

### 🚧 Currently In Development

The feature set and system architecture have been defined.

**Next step: Building Rudo from scratch.**

---

Built with ☕, debugging, and a refusal to manually refresh websites forever.

</div>
