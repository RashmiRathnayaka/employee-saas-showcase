# Employee Management SaaS

**A multi-tenant HR platform: a web portal for HR, managers and admins, and a mobile app for employees, working together in real time.**

Companies sign up, start a free trial and pay monthly or yearly. Each company gets its own isolated workspace.

![Demo preview](screenshots/demo-preview.gif)

▶️ **[Watch the full demo video (53 s)](employee-saas-demo.mp4)**

> 🚧 **Status:** in active development. The source code is private.
> 💬 Interested in a live demo, or want to give feedback? Message me on LinkedIn (Rashmi Rathnayaka) or open an issue in this repository.

---

## What it does

| | |
|---|---|
| 🕘 **Attendance** | Employees check in from the mobile app with GPS. HR sees it on the web straight away. |
| 🌴 **Leave** | Leave types, balances, half-days and holiday-aware working days. Approval flow: manager → HR. |
| 📄 **Sick-leave proofs** | Uploads are checked by their real file content and reviewed only by HR. |
| 📍 **Site visits** | Field staff check in at customer sites, and managers see where they are. |
| 🔔 **Notifications** | In-app, phone push and email, sent by a background worker. |
| 👥 **Roles** | Super Admin, Company Admin, HR, Manager and Employee. |
| 💳 **Subscriptions** | Plans, free trials and automatic monthly / yearly renewals through PayHere, with a Super Admin dashboard. |

## Screenshots

**Employee checks in on the phone → HR sees it on the web**
![Attendance sync](screenshots/01-attendance-sync.png)

**Leave request on mobile → approval on the web → push notification**
![Leave approval](screenshots/02-leave-approval.png)

**Site visits with GPS**
![Site visits](screenshots/03-site-visits.png)

**Super Admin: companies, plans and payments** *(sample data)*
![Super Admin](screenshots/04-super-admin.png)

![Features](screenshots/05-features.png)

## Engineering highlights

- **Multi-tenant by design:** every request can only see its own company's data.
- **No double-spent leave:** database transactions and row locks stop two approvals from using the same balance, with CHECK constraints as a backstop.
- **The API is the security boundary:** every permission is enforced on the server, not only in the UI.
- **Secure auth:** httpOnly cookies on web, tokens on mobile, 15-minute access tokens and refresh tokens stored only as hashes.
- **Safe uploads:** files are validated by their real content, not by their extension.
- **Tested:** Vitest with a separate test database that is reset before every test.
- **Monorepo:** shared Zod schemas and types used by the API, web and mobile apps.

## Tech stack

TypeScript · React + Vite · Expo (React Native) · Node.js + Express · Prisma · PostgreSQL · Docker · Vitest · Zod · PayHere

## Architecture (high level)

```
 Web portal (React)          Mobile app (Expo)
 Admin · HR · Manager        Employee
          \                     /
           \  HTTPS / JSON     /
            v                 v
      API  /api/v1  (Node.js + Express)
      logged in? → company active? → subscription active?
      → module enabled? → role allowed? → valid data?
                     |
        PostgreSQL (Prisma)   +   Background worker
                                  (push, email, reminders)
```

---

**Built by [Rashmi Rathnayaka](https://github.com/RashmiRathnayaka)** · Full Stack Developer

© 2026 Rashmi Rathnayaka. All rights reserved. The screenshots, video and text in this repository may not be copied or reused without permission.
