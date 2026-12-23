# PostOrbit

[![Live Preview](https://img.shields.io/badge/Live_Preview-post--orbit.xcodes.website-0d6efd?style=for-the-badge)](https://post-orbit.xcodes.website)
[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)

**PostOrbit** is a multilingual social media publishing platform for creating, scheduling, and distributing content across YouTube, TikTok, and Facebook Pages from one dashboard.

Built with Laravel 12, it combines a responsive management interface, API integration support, asynchronous publishing jobs, and per-platform publication tracking in a single operational workflow.

## Platform Highlights

- **Unified Social Publishing** — Publish media to YouTube channels, TikTok creator accounts, and managed Facebook Pages.
- **Flexible Post Modes** — Publish immediately, schedule for a future time, or save as a draft.
- **Independent Target Status** — Track every social account separately with pending, publishing, published, failed, and skipped states.
- **Reliable Background Execution** — Laravel Scheduler discovers due posts every minute and dispatches isolated queue jobs for each target.
- **Built-in Recovery** — Retry failed work, refresh supported OAuth tokens, and reconnect accounts whose authorization is no longer valid.
- **Media Lifecycle Management** — Store uploaded media once and automatically clean up temporary files after successful publishing.
- **Bilingual Management** — English and Arabic interfaces with LTR/RTL layouts, plus editable multilingual CMS content.
- **Integration Support** — Provide API-driven workflows for connected social accounts and publication monitoring.

## Publishing Workflow

```text
Create or schedule a post
        |
        v
Attach media and select target accounts
        |
        v
Scheduler detects due targets every minute
        |
        v
Queue worker processes each target independently
        |
        v
Publish -> Track status -> Retry or reconnect if needed
        |
        v
Finalize the post and clean up temporary media
```

Post targets are processed independently, so a delay or failure on one platform does not block the others.

## Core Features

### Social Account Management

- YouTube OAuth connection with multiple channels per Google account.
- TikTok Login Kit and direct video publishing integration.
- Facebook Page connection with photo and video publishing.
- Token refresh where supported and explicit reconnect handling for invalid authorization.

### Post Management

- Rich text and media creation.
- Immediate, scheduled, and draft states.
- Keyword, platform, status, and date filtering.
- Lazy-loaded previews and on-demand video playback.
- Direct external links for successful publications.
- Target-level status messages and one-click retry actions.

### Administration

- User and account-permission management.
- Site branding, logos, SEO metadata, and footer social links.
- Multilingual CMS pages and interface translation management.
- Persistent light and dark themes.
- Responsive dashboard, tablet, and mobile layouts.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | PHP 8.2+, Laravel 12 |
| Database | MySQL / SQLite support for development and testing |
| Asynchronous Processing | Laravel Queue, scheduled dispatch, unique jobs |
| Integrations | Google API / YouTube, TikTok APIs, Facebook Graph API |
| Authentication | Laravel authentication and OAuth2 integrations |
| Frontend | Blade, Bootstrap 5, jQuery, Bootstrap Icons, TinyMCE |
| Asset Pipeline | Vite |
| Testing | PHPUnit, Laravel application tests |

## Architecture & Engineering

- **Service-oriented integrations** separate social-provider behavior, publishing orchestration, account management, and media handling.
- **Queue-based publishing** isolates each social target and runs publication work outside the web request lifecycle.
- **Scheduled dispatch** discovers due publication targets every minute and prevents overlapping dispatch runs.
- **Unique background jobs** prevent duplicate processing for the same target during a 24-hour window.
- **Per-target state machine** preserves the result and error message for every platform independently.
- **Localized Blade templates** support bilingual interfaces and admin-managed page content.
- **Modular frontend scripts** keep dashboard behavior organized by feature area.

## Quality & Verification

The project includes PHPUnit coverage across application features, authentication, authorization, routes, services, controllers, models, jobs, database behavior, and integrations.

Current verification records show **37 executed PHPUnit tests with zero failures**.

## Screenshots

### Landing Page

![PostOrbit Landing Page](screenshot/home.png)

### Posts Management

![Posts Dashboard](screenshot/posts.png)

### Social Accounts & Channels

![Connected Social Accounts](screenshot/social-accounts.png)

### API Integration

![API Token Management](screenshot/api-token.png)
