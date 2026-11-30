# Muhammad Ahmad | Full-Stack Portfolio Platform

A modern portfolio and blogging platform built with **Laravel 13, Vue.js 3, and TypeScript**. Showcase projects, publish technical articles, manage content, and interact with visitors through an AI-powered chatbot.

**Developer:** [Muhammad Ahmad](https://github.com/sheikhahmad62720)  
**Role:** Vue.js & Laravel Developer at NBTHUB, Pakistan

---

## 🚀 Features

- **Portfolio:** Showcase projects, skills, experience, and education.
- **Blog:** Create, edit, publish, and manage articles with categories and tags.
- **Admin Dashboard:** Manage content, contacts, and platform analytics.
- **AI Chatbot:** Integration with OpenAI, Google Gemini, and Anthropic Claude.
- **Contact & Newsletter:** Handle inquiries and newsletter subscriptions.
- **Media Management:** Organize portfolio and blog assets.
- **Authentication:** Secure login with Laravel Sanctum and role-based permissions.
- **Modern UI:** Responsive design with dark and light themes.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| PHP 8.3+ | Backend |
| Laravel 13 | Backend Framework |
| Laravel Sanctum | Authentication |
| Vue.js 3 | Frontend |
| TypeScript | Type Safety |
| Pinia | State Management |
| Vue Router | Routing |
| Tailwind CSS | Styling |
| SQLite / MySQL | Database |
| Vite | Build Tool |

---

## 📁 Project Structure

```text
Ahmad_Portfolio/
├── app/              # Laravel application
├── bootstrap/        # Application bootstrap
├── config/           # Configuration
├── database/         # Migrations and seeders
├── docs/             # Documentation
├── public/           # Public assets
├── resources/
│   ├── js/           # Vue frontend
│   ├── css/          # Stylesheets
│   └── views/        # Blade templates
├── routes/           # Application routes
├── storage/          # Application storage
├── tests/            # Automated tests
├── composer.json
└── package.json
```

---

## ⚙️ Installation

**Requirements:** PHP 8.3+, Composer 2.x, Node.js 20+, and NPM 10+.

**1. Clone Repository**

```bash
git clone <repo-url>
cd Ahmad_Portfolio
```

**2. Install Dependencies**

```bash
composer install
npm install
```

**3. Configure Environment**

```bash
cp .env.example .env
php artisan key:generate
```

**4. Configure Database**

Create `database/database.sqlite` and configure SQLite in `.env`.

Windows PowerShell:

```powershell
New-Item database/database.sqlite -ItemType File
```

**5. Run Migrations**

```bash
php artisan migrate --seed
```

**6. Build Frontend**

```bash
npm run build
```

**7. Start Application**

```bash
php artisan serve
```

Open: http://localhost:8000

---

## 💻 Development Commands

| Command | Description |
|---|---|
| `composer setup` | Initial project setup |
| `composer dev` | Start development environment |
| `composer test` | Run automated tests |
| `npm run dev` | Start Vite server |
| `npm run build` | Build production assets |
| `php artisan migrate` | Run migrations |
| `php artisan migrate --seed` | Run migrations and seeders |
| `php artisan serve` | Start Laravel server |

---

## 📚 Documentation

For additional technical documentation, architecture details, and project information, see the `docs/` directory.

---

## 👨‍💻 About Me

I'm a Full-Stack Developer focused on building scalable web applications, REST APIs, and modern user experiences using Laravel, Vue.js, PHP, TypeScript, and JavaScript.

**GitHub:** [@sheikhahmad62720](https://github.com/sheikhahmad62720)

---

## 📄 License

**Proprietary License**

Copyright © 2026 Muhammad Ahmad. All rights reserved.

Unauthorized redistribution, modification, or commercial use is prohibited without explicit permission.
