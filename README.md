# Imran Hasan Badhon — Personal Portfolio

A personal portfolio website built with Laravel to present my professional background, technical skills, selected projects, and contact information.

**Live website:** https://imran-hasan-badhon-portfolio.onrender.com  
**GitHub:** https://github.com/imranbrand  
**LinkedIn:** https://www.linkedin.com/in/imran-hasan-b4a4921a7/

## Overview

The portfolio is designed as a central professional profile for software engineering opportunities, higher-study applications, and research collaboration. It highlights my work in web development and AI/computer vision.

## Main Sections

- Professional introduction and background
- About and technical skills
- Selected software and AI projects
- Education
- Contact information

## Technology Stack

- PHP
- Laravel
- Blade
- HTML
- CSS
- JavaScript

## Run Locally

### Requirements

- PHP (compatible with the project's Composer dependencies)
- Composer
- Node.js and npm
- A database supported by the project's Laravel configuration

### Setup

```bash
git clone https://github.com/imranbrand/imran-hasan-badhon-portfolio.git
cd imran-hasan-badhon-portfolio
composer install
copy .env.example .env
php artisan key:generate
npm install
npm run build
php artisan serve
```

Configure the database and other environment-specific values in `.env` before running migrations or database-dependent features.

Open http://127.0.0.1:8000 in your browser.

## Author

**Imran Hasan Badhon**

- Portfolio: https://imran-hasan-badhon-portfolio.onrender.com
- GitHub: https://github.com/imranbrand
- LinkedIn: https://www.linkedin.com/in/imran-hasan-b4a4921a7/
- Email: imranhasan10022@gmail.com

## Note

This repository contains the portfolio application source code. Do not commit environment files, credentials, API keys, or production secrets.
