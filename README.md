# Classroom Clone

A Laravel-based classroom management web application inspired by Google Classroom. It provides tools for creating classrooms, organizing classwork, managing members, handling submissions, and supporting subscription-based access.

## Overview

Classroom Clone is a full-stack Laravel application that models core classroom workflows: teachers/admins can create classrooms, post classwork and topics, invite people, and review submissions, while users can join classrooms and participate in class activities. The project also includes an API (v1) secured with Laravel Sanctum, localization support, and payment/subscription-related modules.

## Features

### Classroom Management
- Create, view, update, and delete classrooms.
- Soft-delete classrooms with trash, restore, and permanent delete flows.
- Join classrooms via signed invitation links.
- Customize classroom appearance.
- Manage classroom members (people view).

### Classwork & Content
- Create and manage classwork within a classroom.
- Organize classwork by topics.
- Post/stream content and comments (based on available controllers/models).
- Upload and manage submissions for classwork; view/download submitted files.

### User & Access
- User authentication scaffolding (Laravel Breeze/Fortify packages present).
- Profile page and profile update endpoint.
- Localization middleware group using `mcamara/laravel-localization`.

### Subscriptions & Payments
- Plans listing page.
- Subscription creation flow.
- Stripe checkout/payment success/cancel routes.
- Stripe webhook endpoint (`/api/payments/stripe/webhook`).

### API (v1)
- Sanctum-based access token authentication (`/api/v1/auth/access-token`).
- Authenticated endpoints for classrooms, classroom classworks, and classroom topics.
- Authenticated user endpoint (`/api/user`).

### Other Implemented/Present Modules
- Database migrations/models for notifications, posts, comments, streams, profiles, plans, features, subscriptions, payments, and admins.
- Configured dependencies for broadcasting (Pusher), Firebase/FCM, Twilio/Vonage notification channels, and OpenAI PHP client (integration depth varies by environment/configuration).

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | PHP ^8.1, Laravel ^10 |
| Frontend | Blade templates, Tailwind CSS, Alpine.js, Vite |
| Database | MySQL (default `.env.example` configuration) |
| Auth | Laravel Sanctum, Laravel Breeze, Laravel Fortify |
| Payments | Stripe PHP SDK (`stripe/stripe-php`) |
| Localization | `mcamara/laravel-localization` |
| Realtime/Broadcasting (deps) | `laravel-echo`, `pusher-js`, `pusher/pusher-php-server` |
| Other notable packages | Guzzle, Laravel Firebase, FCM/Twilio/Vonage notification channels, OpenAI PHP client |
| Testing/Dev | PHPUnit, Laravel Pint, Laravel Sail, Spatie Ignition |

## Project Structure

```text
classroom-clone/
├── app/
│   ├── Http/Controllers/        # Web, API (v1), Auth, and Webhook controllers
│   ├── Models/                  # Eloquent models (Classroom, Classwork, Topic, Submission, etc.)
│   └── ...
├── bootstrap/
├── config/
├── database/
│   └── migrations/              # Schema migrations for core domain and supporting tables
├── lang/                        # Localization resources
├── public/                      # Public entry point and assets
├── resources/
│   ├── views/                   # Blade views (classroom, auth, profile, layouts, etc.)
│   └── ...
├── routes/
│   ├── web.php                  # Web routes (classrooms, classwork, topics, plans, payments)
│   ├── api.php                  # API v1 routes and Stripe webhook
│   └── auth.php                 # Auth routes
├── tests/
├── composer.json
├── package.json
├── docker-compose.yml
└── vite.config.js
```

## Requirements

- PHP >= 8.1
- Composer
- Node.js and npm
- MySQL (or another database supported by Laravel, configured via `.env`)
- A web server/runtime compatible with Laravel (e.g. `php artisan serve`)

## Installation & Setup

1. **Clone the repository and enter the project directory**

   ```bash
   git clone <repository-url>
   cd classroom-clone
   ```

2. **Install PHP dependencies**

   ```bash
   composer install
   ```

3. **Install frontend dependencies**

   ```bash
   npm install
   ```

4. **Create the environment file and generate the app key**

   ```bash
   copy .env.example .env
   php artisan key:generate
   ```

   On macOS/Linux use:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Configure environment variables**

   Update `.env` with your local settings (database, mail, etc.). Default database values from `.env.example`:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=classroom_clone
   DB_USERNAME=root
   DB_PASSWORD=
   ```

   Configure additional services only if you intend to use them (Stripe, Pusher, mail, Firebase/FCM, Twilio/Vonage, etc.).

6. **Run database migrations**

   ```bash
   php artisan migrate
   ```

7. **(Optional) Create storage symlink**

   ```bash
   php artisan storage:link
   ```

## Running the Application

Start the Laravel development server:

```bash
php artisan serve
```

In a separate terminal, start the Vite dev server:

```bash
npm run dev
```

The application will typically be available at `http://localhost:8000`.

### Production build (frontend assets)

```bash
npm run build
```

## Usage

- Register/log in (auth scaffolding is included via Breeze/Fortify packages).
- Create a classroom and manage its settings.
- Add topics and classwork to organize classroom content.
- Invite or share a join link so users can join a classroom.
- View classroom people/members.
- Submit classwork and review submissions.
- View available plans and use the subscription/payment flow (requires Stripe configuration).

## Database

The project includes migrations for core and supporting entities, including:

- `users`, `password_reset_tokens`, `personal_access_tokens`
- `classrooms`, `classroom_user`
- `topics`, `classworks`, `classwork_user`
- `posts`, `comments`, `streams`, `submissions`
- `profiles`, `notifications`
- `plans`, `features`, `plan_feature`, `subscriptions`, `payments`
- `admins`

Refer to `database/migrations/` for the authoritative schema.

## API Notes

The API is versioned under `/api/v1` and uses Sanctum for authentication.

Examples of available endpoints (see `routes/api.php` for full details):

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/access-token` | Create an access token (guest) |
| GET | `/api/v1/auth/access-tokens` | List access tokens (auth) |
| DELETE | `/api/v1/auth/access-tokens` | Revoke access tokens (auth) |
| API Resource | `/api/v1/classrooms` | Classroom CRUD |
| API Resource | `/api/v1/classroom.classworks` | Classwork CRUD (nested) |
| API Resource | `/api/v1/classroom.topics` | Topic CRUD (nested) |
| POST | `/api/payments/stripe/webhook` | Stripe webhook handler |

## Testing

Run the test suite with:

```bash
php artisan test
```

or

```bash
./vendor/bin/phpunit
```

## Notes

- Some integrations (Stripe, Pusher, Firebase/FCM, mail, Twilio/Vonage, OpenAI) require valid credentials and environment configuration.
- This repository currently contains the default Laravel `LICENSE`/framework README heritage in history; the application itself is a custom classroom project built on Laravel.

## Contributing

Contributions are welcome. For small changes, open a pull request with a clear description. For larger changes, open an issue first to discuss the proposed approach.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT). Review the repository's licensing needs for your own use/distribution of this project.
