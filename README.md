# VH Engineering — Workshop, Accounts & Billing System

A lightweight Windows desktop & real-time mobile/web management system built for **VH Engineering**.

## Features

- **Jobs & Pricing**: Track engineering jobs, customer details, job status (`Pending`, `In Progress`, `Completed`), job prices, advance/partial payments, and remaining balances.
- **Money Received (Income)**: Record payments (Cash, Bank Transfer, Cheque, Card) linked to jobs or as general receipts.
- **Company Expenses**: Categorized expense tracking (`Materials & Parts`, `Labor / Salaries`, `Electricity & Utilities`, `Transport & Fuel`, `Equipment & Tools`, `Other`).
- **Home Deposit**: Track personal/home cash drawings separately and see remaining company cash balance.
- **Quotations & Invoices**: Create multi-item Quotations and Invoices with discounts and advance payments, convert Quotations into Invoices or Jobs in 1 click, and download A4 PDFs.
- **Monthly PDF Report**: Generate a 1-click A4 Monthly Financial Statement (saved in `Reports/` and downloaded as `.pdf`), or print directly.
- **Single-Language Switch**: Switch cleanly between **English** and **සිංහල** (pure single-language UI and PDF formats).
- **Real-Time Mobile & Home Auto-Sync**:
  - **Workshop Wi-Fi (Instant SSE)**: Mobile updates appear immediately on the PC screen.
  - **View from Home / Anywhere (Cloud Sync)**: Connect a free Firebase Realtime Database + GitHub Pages so you can view and update workshop jobs from home or mobile even when the workshop PC is off.
- **Local File Storage & Backup**: Data is saved locally in `data/vh-data.json` with `.json` Backup/Restore and `.csv` export.

## How to Run at the Workshop (Windows)

1. Double-click **`VH Engineering.exe`** (or **`Open VH Engineering.bat`**).
2. Optionally run **`Create Desktop Shortcut.bat`** to place an icon on your Windows Desktop.

## How to View & Update from Home (Web + Mobile)

1. Upload these files to a GitHub repository and enable **Settings → Pages** (Branch: `main`, folder: `/ (root)`). You will get a web URL like `https://<username>.github.io/<repo>/`.
2. Create a free **Firebase Realtime Database** (Spark plan) in Firebase Console and copy its database URL (e.g., `https://your-project-default-rtdb.firebaseio.com`).
3. In the app, go to **Settings & Backup → Cloud Sync**, paste your **Firebase Database URL** and **Hosted Web App URL**, and click **Save & Connect Cloud**.
4. Click **Copy Home / Mobile Link** and open that link on your phone or home browser — it connects automatically and syncs updates in real time!

## Build from Source

```bat
build.bat
```
