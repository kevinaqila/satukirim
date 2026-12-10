# SatuKirim — Multi-Courier Logistics & COD Aggregator for Indonesian SMEs

[![Live Demo](https://img.shields.io/badge/Live%20Demo-satukirim.app-853953?style=flat-square&logo=googlechrome&logoColor=white)](https://satukirim.app)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-v3-9553E9?style=flat-square&logo=inertia&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-853953?style=flat-square)

**SatuKirim** is a full-stack web application built for Indonesian SMEs (UMKM) to compare multi-courier shipping rates, create prepaid & Cash-on-Delivery (COD) shipments, track deliveries in real time, automate WhatsApp customer notifications, and manage COD wallet disbursements from a single dashboard.

**Live Demo:** https://satukirim.app

---

## Key Features

### Public Landing & Self-Service Tools
- **Instant Rate Calculator**: Compare real-time shipping rates and ETAs across major Indonesian couriers (JNE, J&T, SiCepat, AnterAja, Pos Indonesia, Ninja, etc.) via Biteship API.
- **Public Waybill Tracking**: Track shipment status and full courier history directly from the landing page (also supports deep-link URLs from WhatsApp notifications).

### Merchant (UMKM) Dashboard
- **Analytics & Quick Actions**: Real-time summary of active shipments, COD balance, quick rate checker, and recent order activity.
- **Multi-Store Management**: Save multiple pickup locations/warehouses with default store selection and soft-delete protection for historical shipments.
- **End-to-End Shipment Management**:
  - Create **Prepaid** (paid via Xendit Invoice) and **COD** shipments with automatic waybill (AWB) generation.
  - Printable thermal/A4 shipping labels (single & bulk print).
  - Excel export with period, status, and search filters.
- **COD Wallet & Payouts**:
  - Automatic COD balance crediting upon delivery.
  - Bank account management and automated payout disbursements via Xendit.
  - Filterable COD transaction and withdrawal history.
- **Automated WhatsApp Notifications**: Queued recipient notifications for waybill issuance, transit updates, out-for-delivery (with COD amount reminder), delivery confirmation, and exception statuses via WhatsApp Gateway (WAHA).

### Super Admin Portal
- **User Management**: Create users, assign roles (`umkm` / `super_admin`), and activate/deactivate accounts.
- **Global Shipment Monitoring**: View and filter all shipments across merchants.
- **Audit Logs**: Track administrative and critical system actions.
- **Platform Settings**: Configure platform-level parameters from the UI.

### Security, Auth & PWA
- **Authentication**: Email/password login, registration, password reset, email verification, and Two-Factor Authentication (2FA) powered by **Laravel Fortify**, plus **Google OAuth** via **Laravel Socialite**.
- **Progressive Web App (PWA)**: Installable mobile experience with a dedicated offline fallback page.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | PHP 8.3+, Laravel 13, Laravel Fortify, Laravel Socialite, Laravel Wayfinder |
| **Frontend** | Vue 3.5, Inertia.js v3, TypeScript, Tailwind CSS v4, Reka UI, TanStack Table, Vue Sonner |
| **Build Tooling** | Vite 8, Vite Plus |
| **External APIs** | Biteship (Shipping & Webhooks), Xendit (Invoices, Disbursements & Webhooks), WhatsApp HTTP API (WAHA) |
| **Quality & Testing** | Pest 5, Larastan (PHPStan), Laravel Pint, `vue-tsc` |

---

## Architecture Highlights

- **Webhook-Driven State Machine**: Biteship and Xendit webhooks automatically synchronize payment status, shipment tracking milestones, COD wallet credits, and disbursement statuses.
- **Queue-Backed Notifications with Deduplication**: WhatsApp notifications run asynchronously via Laravel Queues (`SendWhatsAppMessageJob`), backed by cache deduplication and a `notification_logs` audit table.
- **Type-Safe Routing**: Uses **Laravel Wayfinder** to generate typed route helpers between Laravel controllers and Vue 3 components.
- **Soft Deletes for Data Integrity**: `stores` and `shipments` preserve historical references even after deletion.

---

## Getting Started

### Prerequisites
- PHP 8.3+ & Composer
- Node.js 20+ & npm
- MySQL / MariaDB (or SQLite for local testing)

### Local Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/logistikku-app.git
   cd logistikku-app
   ```

2. **Install dependencies & initialize environment**
   ```bash
   composer run setup
   ```
   This installs PHP & JS dependencies, copies `.env.example` to `.env`, generates `APP_KEY`, runs migrations, and builds frontend assets.

3. **Configure environment variables**
   Update `.env` with your database credentials and third-party API keys:
   - `BITESHIP_API_KEY` — Biteship shipping & tracking API
   - `XENDIT_SECRET_KEY`, `XENDIT_CALLBACK_TOKEN` — Xendit payment & disbursement API
   - `WHATSAPP_ENABLED`, `WHATSAPP_BASE_URL`, `WHATSAPP_API_KEY`, `WHATSAPP_SESSION` — WhatsApp Gateway (WAHA)
   - `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` — Google OAuth

4. **Seed initial Super Admin (optional)**
   ```bash
   php artisan db:seed --class=SuperAdminSeeder
   ```

5. **Run the development server**
   ```bash
   composer run dev
   ```
   This starts the Laravel server, queue listener, and Vite dev server concurrently.

---

## Testing & Code Quality

```bash
# Run Pest test suite
php artisan test --compact

# PHP code style check & fix (Laravel Pint)
composer run lint

# Static analysis (PHPStan / Larastan)
composer run types:check

# Frontend TypeScript check
npm run types:check
```

---

## License

This project is open-sourced under the [MIT license](https://opensource.org/licenses/MIT).
