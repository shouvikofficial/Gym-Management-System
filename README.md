![DiuGym — Fitness Center Management System](docs/cover.svg)

# DiuGym — Fitness Center Management System

A PHP/MySQL web application for managing a fitness center, built as a web engineering course project.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## Overview

DiuGym is a web-based fitness center management system. Admins manage members, trainers, schedules and payments; members register, log in, and view their profile, schedule and payments. The public site presents the gym with hero, about, classes, trainers, pricing, testimonials and contact sections, in a responsive layout with a mobile menu.

## Key features

- **Accounts** — registration, login and password change (`register.php`, `login.php`, `change_password.php`), with session-based login and role-aware dashboards under `dashboards/`
- **Member area** — profile and account settings pages (`profile.php`, `settings.php`)
- **Membership & payments** — membership plans and purchase flow with a purchase-success page (`membership.php`, `purchase.php`, `purchase_success.php`)
- **Responsive front end** — HTML/CSS/JavaScript in `assets/` (primary colour `#ff6b6b`), mobile menu and media-query layouts
- **Database** — MySQL schema/setup in `database_setup.sql`; design tables cover `users`, `members`, `trainers`, `classes` and `payments` (see `fitnessCenter.md`)
- **Documentation** — project notes in `fitnessCenter.md`, a code guide in the original README, and the final project report (`.docx`) in the repository

## Tech stack

- **Frontend:** HTML, CSS, JavaScript (`assets/`)
- **Backend:** PHP (server-side handlers in `backend/`, shared code in `includes/`)
- **Database:** MySQL

## Project structure

```text
.
├── index.php                 # Landing page
├── start.php                 # Entry/start page
├── register.php / login.php  # Account creation and sign-in
├── profile.php               # Member profile
├── settings.php              # Account settings
├── change_password.php       # Password change
├── membership.php            # Membership plans/info
├── purchase.php              # Purchase flow
├── purchase_success.php      # Purchase confirmation
├── dashboards/               # Role dashboards
├── backend/                  # Server-side handlers
├── includes/                 # Shared PHP includes
├── assets/                   # CSS / JS / images
├── database_setup.sql        # MySQL database setup
└── fitnessCenter.md          # Project design notes
```

## Getting started

1. Install a local PHP + MySQL stack (for example XAMPP, MAMP, or PHP's built-in server with a separate MySQL server).
2. Create a MySQL database and import `database_setup.sql`.
3. Update the database connection settings used by the app (see `includes/` / `backend/`) to match your local MySQL credentials.
4. Serve the project root with your PHP server and open `index.php` in the browser.

## Author

**Shouvik Dhali** — CSE graduate, research & development

- GitHub: https://github.com/shouvikofficial
- Portfolio: https://shouvikdhali.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mehshouvik420
