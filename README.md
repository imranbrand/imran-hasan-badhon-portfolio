# Imran Hasan Badhon — Personal Portfolio

A Laravel-powered personal portfolio presenting my professional background, technical skills, selected projects, and contact information.

<p>
  <a href="https://imran-hasan-badhon-portfolio.onrender.com"><img src="https://img.shields.io/badge/Live%20Portfolio-Visit-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live portfolio"></a>
  <a href="https://github.com/imranbrand"><img src="https://img.shields.io/badge/GitHub-imranbrand-181717?logo=github" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/PHP-Laravel-FF2D20?logo=laravel&logoColor=white" alt="Laravel">
</p>

- **Live website:** [imran-hasan-badhon-portfolio.onrender.com](https://imran-hasan-badhon-portfolio.onrender.com)
- **LinkedIn:** [Imran Hasan Badhon](https://www.linkedin.com/in/imran-hasan-b4a4921a7/)

## Demo Preview

![Portfolio preview image](https://raw.githubusercontent.com/imranbrand/imran-hasan-badhon-portfolio/main/public/images/og.jpg)

## Contents

- [Overview](#overview)
- [Website Sections](#website-sections)
- [Technology Stack](#technology-stack)
- [Run Locally](#run-locally)
- [Environment Configuration](#environment-configuration)
- [Deployment](#deployment)
- [Security Notes](#security-notes)
- [Author](#author)

## Overview

The portfolio acts as a central professional profile for software engineering opportunities, higher-study applications, and research collaboration. It highlights work across web development, AI, and computer vision.

## Website Sections

- Professional introduction and summary
- About and technical skills
- Selected projects and project details
- Education and academic background
- Contact information

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | PHP, Laravel |
| Templating | Blade |
| Frontend | HTML, CSS, JavaScript |
| Build tooling | Node.js, npm |
| Deployment | Render |

## Run Locally

### Prerequisites

Install the following before starting:

- PHP version compatible with the project's Composer dependencies
- Composer
- Node.js and npm
- A database supported by the project's Laravel configuration, if required

### Installation

```bash
git clone https://github.com/imranbrand/imran-hasan-badhon-portfolio.git
cd imran-hasan-badhon-portfolio

composer install
cp .env.example .env
php artisan key:generate

npm install
npm run build

php artisan serve
```

On Windows Command Prompt, use `copy .env.example .env` instead of `cp .env.example .env`.

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

### Environment Configuration

Review the generated `.env` file and configure the database and any environment-specific settings before running database-dependent features.

If the application uses migrations in your local environment, review them before running:

```bash
php artisan migrate
```

## Deployment

The public portfolio is hosted on Render:

[Open the live portfolio](https://imran-hasan-badhon-portfolio.onrender.com)

Deployment settings and environment variables should be configured in the hosting dashboard. Never commit production credentials or secrets to the repository.

## Security Notes

- Keep `.env` out of version control.
- Never commit API keys, passwords, database credentials, or private tokens.
- Use environment variables for deployment-specific configuration.

## Author

**Imran Hasan Badhon**

- [Portfolio](https://imran-hasan-badhon-portfolio.onrender.com)
- [GitHub](https://github.com/imranbrand)
- [LinkedIn](https://www.linkedin.com/in/imran-hasan-b4a4921a7/)
- [Email](mailto:imranhasan10022@gmail.com)
