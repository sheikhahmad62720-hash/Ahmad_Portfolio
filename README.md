# Muhammad Ahmad | Full-Stack Portfolio Platform

A modern full-stack portfolio and blogging platform built with **Laravel 13, Vue.js 3, and TypeScript**. Designed to showcase professional projects, publish technical articles, manage content through an admin dashboard, and provide an interactive visitor experience.

**Developer:** [Muhammad Ahmad](https://github.com/sheikhahmad62720)  
**Role:** Vue.js & Laravel Developer at NBTHUB, Pakistan

---

## 🚀 Features

- **Portfolio:** Showcase projects, technical skills, professional experience, and education.
- **Blog Management:** Create, edit, publish, and manage technical articles with categories and tags.
- **Admin Dashboard:** Manage portfolio content, blog posts, contact inquiries, and platform analytics.
- **AI-Powered Chatbot:** Integration with OpenAI, Google Gemini, and Anthropic Claude.
- **Contact & Newsletter:** Manage visitor inquiries and newsletter subscriptions.
- **Media Management:** Organize and manage portfolio images, blog assets, and other media.
- **Authentication & Authorization:** Secure authentication using Laravel Sanctum with role-based permissions.
- **Modern UI/UX:** Responsive interface with dark and light themes.
- **RESTful APIs:** Structured backend APIs for efficient application communication.
- **Type-Safe Frontend:** TypeScript-powered Vue.js components for maintainable frontend development.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| PHP 8.3+ | Backend Development |
| Laravel 13 | Backend Framework |
| Laravel Sanctum | Authentication |
| Vue.js 3 | Frontend Framework |
| TypeScript | Type Safety |
| Pinia | State Management |
| Vue Router | Frontend Routing |
| Tailwind CSS | UI Styling |
| SQLite / MySQL | Database |
| Vite | Frontend Build Tool |
| JavaScript | Frontend Development |
| REST APIs | Backend Communication |

---

## 📁 Project Structure

```text
Ahmad_Portfolio/
├── app/                # Laravel application logic
├── bootstrap/          # Application bootstrap
├── config/             # Configuration files
├── database/           # Migrations, factories, and seeders
├── docs/               # Project documentation
├── public/             # Public assets
├── resources/
│   ├── js/             # Vue.js frontend
│   ├── css/            # Stylesheets
│   └── views/          # Blade templates
├── routes/              # Application routes
├── storage/             # Logs and application storage
├── tests/               # Automated tests
├── composer.json         # PHP dependencies
└── package.json          # JavaScript dependencies
```

---

## ⚙️ Installation & Setup

### Requirements

- PHP 8.3+
- Composer 2.x
- Node.js 20+
- NPM 10+
- SQLite or MySQL

### 1. Clone the Repository

```bash
git clone <repo-url>
cd Ahmad_Portfolio
```

### 2. Install Dependencies

```bash
composer install
npm install
```

### 3. Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Configure Database

Create the SQLite database file and configure the database connection in `.env`.

**Windows PowerShell:**

```powershell
New-Item database/database.sqlite -ItemType File
```

### 5. Run Database Migrations

```bash
php artisan migrate --seed
```

### 6. Build Frontend Assets

```bash
npm run build
```

### 7. Start the Application

```bash
php artisan serve
```

Open the application:

```text
http://localhost:8000
```

---

## 💻 Development Commands

| Command | Description |
|---|---|
| `composer setup` | Initial project setup |
| `composer dev` | Start development environment |
| `composer test` | Run automated tests |
| `npm run dev` | Start Vite development server |
| `npm run build` | Build production assets |
| `php artisan migrate` | Run database migrations |
| `php artisan migrate --seed` | Run migrations and seeders |
| `php artisan serve` | Start Laravel development server |

---

## 📚 Documentation

For additional technical documentation, architecture details, setup instructions, and project information, refer to the [`docs/`](docs/) directory.

---

## 👨‍💻 About Me

I'm a **Full-Stack Developer** specializing in building scalable web applications, RESTful APIs, and modern user experiences.

My primary technologies include **Laravel, PHP, Vue.js, TypeScript, and JavaScript**. I focus on writing clean, maintainable code and developing practical solutions to real-world problems.

**GitHub:** [@sheikhahmad62720](https://github.com/sheikhahmad62720)

**Role:** Vue.js & Laravel Developer at NBTHUB, Pakistan

---

## 📄 License

**Proprietary License**

Copyright © 2026 Muhammad Ahmad. All rights reserved.

Unauthorized redistribution, modification, or commercial use is prohibited without explicit permission from the copyright holder.
