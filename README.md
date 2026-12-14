# Muhammad Ahmad | Full-Stack Portfolio

A modern portfolio and blogging platform built with **Laravel 13, Vue.js 3, and TypeScript**. It showcases projects, skills, experience, technical articles, and includes a powerful admin dashboard for content management.

**Developer:** Muhammad Ahmad  
**Role:** Vue.js & Laravel Developer at NBTHUB, Pakistan  
**GitHub:** [@sheikhahmad62720](https://github.com/sheikhahmad62720)

---

## 🚀 Features

- **Portfolio:** Showcase projects, skills, experience, and education.
- **Blog:** Create and manage articles, categories, and tags.
- **Admin Dashboard:** Manage content, inquiries, and analytics.
- **AI Chatbot:** Integration with OpenAI, Gemini, and Claude.
- **Contact & Newsletter:** Handle inquiries and subscriptions.
- **Media Management:** Organize images and other assets.
- **Authentication:** Secure login with role-based permissions.
- **Modern UI:** Responsive design with dark and light themes.
- **REST APIs:** Structured backend API architecture.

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

## ⚙️ Installation & Setup

**Requirements:** PHP 8.3+, Composer 2.x, Node.js 20+, NPM 10+, SQLite or MySQL.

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

**4. Setup Database**

For SQLite (Windows PowerShell):

```powershell
New-Item database/database.sqlite -ItemType File
```

Configure your database in `.env`, then run:

```bash
php artisan migrate --seed
```

**5. Build Assets**

```bash
npm run build
```

**6. Start Application**

```bash
php artisan serve
```

Open: `http://localhost:8000`

---

## 💻 Development Commands

| Command | Description |
|---|---|
| `composer dev` | Start development environment |
| `composer test` | Run tests |
| `npm run dev` | Start Vite server |
| `npm run build` | Build production assets |
| `php artisan migrate` | Run migrations |
| `php artisan serve` | Start Laravel server |

---

## 📁 Project Structure

```text
Ahmad_Portfolio/
├── app/              # Laravel application
├── bootstrap/        # Bootstrap files
├── config/           # Configuration
├── database/         # Migrations and seeders
├── docs/             # Documentation
├── public/           # Public assets
├── resources/
│   ├── js/           # Vue.js frontend
│   ├── css/          # Stylesheets
│   └── views/        # Blade templates
├── routes/           # Application routes
├── storage/          # Application storage
├── tests/            # Automated tests
├── composer.json
└── package.json
```

---

## 👨‍💻 About Me

I'm a **Full-Stack Developer** focused on building scalable web applications, RESTful APIs, and modern user experiences.

**Technologies:** Laravel, PHP, Vue.js, TypeScript, and JavaScript.

**GitHub:** [github.com/sheikhahmad62720](https://github.com/sheikhahmad62720)

---

## 📚 Documentation

For technical details and additional project information, see the [`docs/`](docs/) directory.

## 📄 License

**Proprietary License**

Copyright © 2026 Muhammad Ahmad. All rights reserved.

Unauthorized redistribution, modification, or commercial use is prohibited without permission.
