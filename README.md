# LKS practice: Shooter game and Gaming Portal API

Practice work for the LKS (Lomba Kompetensi Siswa) web technology modules. The repo has two parts.

## Client side: Shooter

A browser target shooting game.

**Play:** [latihan-lks.vercel.app](https://latihan-lks.vercel.app)

![Shooter start menu](docs/shooter.jpg)

- Enter a username, then pick a level (Easy, Medium or Hard), a gun and a target style.
- Click the targets as they pop up to score points. The timer is 30 seconds on Easy, 20 on Medium and 15 on Hard.
- Results are saved in the browser (localStorage) and shown on a leaderboard, with details for each run.

Built with plain HTML, CSS and JavaScript. Open `CLIENT SIDE/index.html` in a browser, or serve the folder with a static server (`npx serve "CLIENT SIDE"`).

## Server side: Gaming Portal

A Laravel API and a React client for a small game portal. Players sign up, browse games, upload game versions and post scores. Admins manage users.

| Part | Stack | Folder |
| --- | --- | --- |
| API | Laravel 12, Laravel Sanctum (token auth with an admin ability), PHP 8.2 | `Laravel 12 (with Sanctum)/backend` |
| Client | React 18 (Create React App), React Router, Axios | `Laravel 12 (with Sanctum)/frontend` |
| HTML templates | The static screens given with the task | `Laravel 12 (with Sanctum)/template-gui` |

A MySQL/MariaDB dump of the practice database is in `Laravel 12 (with Sanctum)/laravel-lks-1.sql`.

### Endpoints (`/api/v1`)

| Method | Path | Who |
| --- | --- | --- |
| POST | `/signup`, `/signin` | anyone |
| POST | `/signout` | logged in |
| GET | `/users/{username}` | logged in |
| GET, POST | `/games` | logged in |
| GET, PUT, DELETE | `/games/{slug}` | logged in |
| POST | `/games/{slug}/upload` | logged in |
| GET | `/games/{slug}/{version}` | logged in |
| GET, POST | `/games/{slug}/scores` | logged in |
| GET, POST | `/users` | admin |
| PUT, DELETE | `/users/{id}` | admin |
| GET | `/admins` | admin |

### Run locally

API:

```bash
cd "Laravel 12 (with Sanctum)/backend"
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan storage:link
php artisan serve
```

Client:

```bash
cd "Laravel 12 (with Sanctum)/frontend"
npm install
npm start
```

The client runs on http://localhost:3000 and calls the API at http://localhost:8000/api/v1 (set in `src/api/api.js`).
