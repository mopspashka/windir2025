<div align="center">

<img src="assets/banner.jpg" alt="Windir Legacy" width="851" />

# windir2025 — Windir Legacy

[English](#en) · [Русский](#ru)

</div>

---
<a id="en"></a>
A server-rendered encyclopedic web archive dedicated to the Norwegian black/folk metal band **Windir** and the Sognametal movement. Built on Express and EJS with MongoDB backing user accounts, persistent sessions, and band member profiles.

<div align="center">
  <img src="assets/valfar.jpg" alt="Terje 'Valfar' Bakken — founder and lead vocalist of Windir" width="240" />
  <br />
  <sub><em>Terje "Valfar" Bakken — founder &amp; lead vocalist of Windir</em></sub>
</div>

### Screenshots

![Windir Legacy home hero](assets/screenshots/home-hero.jpg)

| Chronicles section | Biography |
| :---: | :---: |
| ![Windir Legacy chronicles](assets/screenshots/home-chronicles.jpg) | ![Windir Legacy biography](assets/screenshots/biography.jpg) |

| Discography | Photo Gallery |
| :---: | :---: |
| ![Windir Legacy discography](assets/screenshots/discography.jpg) | ![Windir Legacy gallery](assets/screenshots/gallery.jpg) |

### Routes & Functionality

| Route | Access | Description |
| :--- | :--- | :--- |
| `GET /` | Public | Overview of Windir & Sognametal, session visit counter, album cards (*Likferd*, *1184*, *Arntor*, *Sóknardalr*), embedded farewell concert video, newsletter form |
| `GET /biography` | Public | Band history from 1994 to 2004 and legacy projects |
| `GET /discography` | Public | Chronological releases starting with 1995 *Sogneriket* |
| `GET /gallery` | Public | Archival photo grid with pure CSS lightbox preview |
| `POST /subscribe`, `GET /success` | Public | Logs submitted email in the server console and renders confirmation |
| `GET/POST /logreg`, `POST /logout` | Public | Sign-in / auto-registration (`HMAC-SHA1` + random salt in `models/user.js`) with sessions stored in MongoDB (`connect-mongo`) |
| `GET /members/:nick` | Authenticated (`checkAuth`) | Band member profiles populated from MongoDB (`valfar`, `hvall`, `sture`, `steingrim`), linked dynamically in the footer via `middlewares/createMenu.js` |

### Tech Stack

- **Server & Views**: `Node.js`, `Express` (`~4.16.1`), `EJS` (`~2.6.1`), `express-ejs-layouts` (`^2.5.1`), `morgan`, `cookie-parser`
- **Database & Sessions**: `MongoDB` (`mongodb` `^7.0.0`), `Mongoose` (`^9.1.2`), `express-session` (`^1.18.2`), `connect-mongo` (`^6.0.0`)

### Installation & Running

Requires **Node.js** (`npm`) and a running **MongoDB** service on `127.0.0.1:27017` (database `windirMongoose2025`).

1. Clone and install packages:
   ```bash
   git clone https://github.com/mopspashka/windir2025.git
   cd windir2025
   npm install
   ```
2. Seed the `WindirMember` collection (`valfar`, `hvall`, `sture`, `steingrim`):
   ```bash
   node seed-members.js
   ```
   *(Optional)* Create a sample user (`Valfar_New`):
   ```bash
   node checkUser.js
   ```
3. Start the Express server:
   ```bash
   npm start
   ```
   Open `http://localhost:3000` (set `PORT` env var to use a different port).

---
<a id="ru"></a>
Веб-архив и энциклопедия, посвящённая норвежской блэк/фолк-метал группе **Windir** и жанру Согнаметал («Windir Legacy»). Серверная часть построена на Express и EJS с хранением пользователей, сессий и профилей участников в MongoDB.

<div align="center">
  <img src="assets/valfar.jpg" alt="Терье «Вальфар» Баккен — основатель и главный вокалист Windir" width="240" />
  <br />
  <sub><em>Терье «Вальфар» Баккен — основатель и главный вокалист Windir</em></sub>
</div>

### Скриншоты

![Windir Legacy главная страница](assets/screenshots/home-hero.jpg)

| Хроники Согна | Биография |
| :---: | :---: |
| ![Windir Legacy хроники](assets/screenshots/home-chronicles.jpg) | ![Windir Legacy биография](assets/screenshots/biography.jpg) |

| Дискография | Фотоальбом / Галерея |
| :---: | :---: |
| ![Windir Legacy дискография](assets/screenshots/discography.jpg) | ![Windir Legacy галерея](assets/screenshots/gallery.jpg) |

### Маршруты и возможности

| Маршрут | Доступ | Что делает |
| :--- | :--- | :--- |
| `GET /` | Открытый | Обзор Windir и Согнаметала, счётчик посещений в сессии, карточки альбомов (*Likferd*, *1184*, *Arntor*, *Sóknardalr*), видео прощального концерта, форма подписки |
| `GET /biography` | Открытый | История группы с 1994 по 2004 год и проекты-наследники |
| `GET /discography` | Открытый | Полная хронология релизов начиная с демо *Sogneriket* (1995) |
| `GET /gallery` | Открытый | Архивная фотогалерея с CSS-лайтбоксом |
| `POST /subscribe`, `GET /success` | Открытый | Принимает email, выводит его в консоль сервера и открывает страницу подтверждения |
| `GET/POST /logreg`, `POST /logout` | Открытый | Вход и авторегистрация (`HMAC-SHA1` + соль в `models/user.js`) с хранением сессий в MongoDB (`connect-mongo`) |
| `GET /members/:nick` | Авторизованным (`checkAuth`) | Страницы участников из MongoDB (`valfar`, `hvall`, `sture`, `steingrim`); меню в футере формируется через `middlewares/createMenu.js` |

### Стек

- **Сервер и шаблоны**: `Node.js`, `Express` (`~4.16.1`), `EJS` (`~2.6.1`), `express-ejs-layouts` (`^2.5.1`), `morgan`, `cookie-parser`
- **База и сессии**: `MongoDB` (`mongodb` `^7.0.0`), `Mongoose` (`^9.1.2`), `express-session` (`^1.18.2`), `connect-mongo` (`^6.0.0`)

### Установка и запуск

Нужны **Node.js** (`npm`) и запущенный сервер **MongoDB** на `127.0.0.1:27017` (база `windirMongoose2025`).

1. Склонируйте репозиторий и установите зависимости:
   ```bash
   git clone https://github.com/mopspashka/windir2025.git
   cd windir2025
   npm install
   ```
2. Заполните коллекцию участников (`valfar`, `hvall`, `sture`, `steingrim`):
   ```bash
   node seed-members.js
   ```
   *(Опционально)* Создать тестового пользователя (`Valfar_New`):
   ```bash
   node checkUser.js
   ```
3. Запустите приложение:
   ```bash
   npm start
   ```
   Откройте `http://localhost:3000` (порт можно изменить через переменную окружения `PORT`).
