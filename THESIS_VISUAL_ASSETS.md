# Thesis Visual Assets — Insertion Guide

Use these files when completing **Chapters 4 and 5** in your Word document (`jalal_chpt_1_2_3.docx`).

## Diagrams (PNG — insert into Word)

| File | Figure | Chapter |
|------|--------|---------|
| `diagrams/figure-4-1-system-architecture.png` | 4.1 Three-tier architecture | Ch. 4 |
| `diagrams/figure-4-2-use-case.png` | 4.2 Use case diagram | Ch. 4 |
| `diagrams/figure-4-4-erd.png` | 4.4 Entity-relationship diagram | Ch. 4 |
| `diagrams/figure-4-5-booking-state.png` | 4.5 Booking status state diagram | Ch. 4 |
| `diagrams/figure-4-29-deployment-architecture.png` | 4.29 Deployment architecture | Ch. 4 |

SVG sources are also available in the same folder for higher quality if needed.

## Screenshots (PNG — insert into Word)

| File | Figure | Description |
|------|--------|-------------|
| `screenshots/figure-4-6-login.png` | 4.6 | Login page |
| `screenshots/figure-4-7-register.png` | 4.7 | Registration (client) |
| `screenshots/figure-4-7-register-artisan.png` | 4.7 | Registration (artisan tab) |
| `screenshots/figure-4-9-home.png` | 4.9 | Home page |
| `screenshots/figure-4-10-artisans.png` | 4.10 | Artisan listing with filters |
| `screenshots/figure-4-12-artisan-profile.png` | 4.12 | Artisan public profile |
| `screenshots/figure-4-13-artisan-dashboard.png` | 4.13 | Artisan dashboard |
| `screenshots/figure-4-15-booking-form.png` | 4.15 | Booking form |
| `screenshots/figure-4-16-client-dashboard.png` | 4.16 | Client dashboard |
| `screenshots/figure-4-23-notifications.png` | 4.23 | Notifications page |
| `screenshots/figure-4-25-admin-dashboard.png` | 4.25 | Admin overview |
| `screenshots/figure-4-26-admin-approvals.png` | 4.26 | Admin approvals |
| `screenshots/figure-4-27-admin-reports.png` | 4.27 | Admin reports |
| `screenshots/figure-5-3-search-plumber.png` | 5.3 | Search test (Plumber filter) |
| `screenshots/figure-5-6-artisan-bookings.png` | 5.6 | Artisan accepts booking |
| `screenshots/figure-5-9-admin-overview.png` | 5.9 | Admin functional test |
| `screenshots/figure-5-10-admin-reviews.png` | 5.10 | Admin review moderation |
| `screenshots/figure-5-14-api-health.png` | 5.14 | API health endpoint |
| `screenshots/figure-5-17-production-home.png` | 5.17 | Live site (Vercel) |

## Still capture manually (optional)

| Figure | How to capture |
|--------|----------------|
| 4.33 phpMyAdmin database | Open http://localhost/phpmyadmin → artisan_db → Screenshot |
| 4.20–4.22 Paystack payment | Requires Paystack test keys in `.env` |
| 5.13 SUS questionnaire | Scan or photograph a completed paper form |
| 5.11 Postman collection | Open Postman → test `/api/auth/login` → screenshot |

## Re-capture screenshots later

```powershell
# 1. Start XAMPP MySQL
# 2. Terminal 1:
cd backend
npm run dev

# 3. Terminal 2:
cd frontend
npm run dev

# 4. Terminal 3:
cd C:\Users\pc\Desktop\WORK\artisan
node scripts/capture-screenshots.mjs
node scripts/capture-screenshots-extra.mjs
```

## Word document text

Full Chapter 4 and 5 text is in: **`docs/THESIS_CHAPTERS_4_AND_5.md`**

Copy into your `.docx` and replace `[INSERT SCREENSHOT: ...]` placeholders with the PNG files above.
