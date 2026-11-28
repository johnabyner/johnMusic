# 🎵 JohnMusic

![Status](https://img.shields.io/badge/status-in__development-yellow)
![React](https://img.shields.io/badge/frontend-React-20232a?logo=react&logoColor=%2361DAFB)
![Node.js](https://img.shields.io/badge/backend-Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/server-Express-000000?logo=express&logoColor=white)
![Zustand](https://img.shields.io/badge/state-Zustand-443e38?logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/language-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/container-Docker-2496ED?logo=docker&logoColor=white)

> A modern full-stack music discovery and downloading platform built with React and Node.js. Explore artists, browse discographies, listen to music, access lyrics, and download individual tracks or entire albums through a modern interface.

---

## 📷 Screenshots

### Home
<img width="1920" height="1080" alt="Home" src="https://github.com/user-attachments/assets/5b68afa1-c6eb-440e-a0ee-b1c6cc2b61bb" />

### Search
<img width="1920" height="1080" alt="searchPage" src="https://github.com/user-attachments/assets/0552948f-0fc7-4796-910e-172e89a7d757" />

### Artist Overview
<img width="1920" height="1080" alt="artistPage" src="https://github.com/user-attachments/assets/7604251a-1bf0-45c9-b78c-91de03f605cc" />
<img width="1920" height="1080" alt="artistPage2" src="https://github.com/user-attachments/assets/fff941fa-80f0-4c4c-95ed-51f17d5da806" />

### Artist Discography
<img width="1920" height="1080" alt="artistShowMoreDiscography" src="https://github.com/user-attachments/assets/51e35b69-e498-4c50-8ce4-957edc472017" />

### Album Details
<img width="1920" height="1080" alt="album" src="https://github.com/user-attachments/assets/a8092b1c-0551-49ba-bc2f-2678a9a742b5" />

---

## 📖 About the Project

JohnMusic is a full-stack music platform designed to bring music discovery and downloading together in one place.

The application allows users to search for artists, explore their discographies, browse albums and releases, listen to individual tracks, access available lyrics, and download music.

With a React frontend and an Express backend, JohnMusic combines dynamic navigation, global state management, and asynchronous operations into a responsive music experience.

---

## 🚀 Technologies Used

### Frontend
- React 19
- Vite
- React Router DOM
- Zustand
- Tailwind CSS
- shadcn/ui
- Lucide React
- JavaScript

### Backend
- Node.js
- Express
- SpotDL
- LRCLIB API
- dotenv
- CORS

### Infrastructure
- Docker
- Docker Compose
- Nginx

---

## ⚡ Technical Highlights

- **Global State Management:** Zustand manages shared application state, including music playback, artist information, and search data.
- **Client-Side Routing:** React Router enables navigation between pages without full-page reloads.
- **Music Downloading:** SpotDL handles individual track and full-album downloads.
- **Download Progress Tracking:** Individual track progress is displayed during album downloads.
- **Lyrics Integration:** LRCLIB provides available lyrics, including synchronized LRC lyrics.
- **API Architecture:** A dedicated Express backend handles application requests and external service integrations.
- **Containerization:** Docker Compose orchestrates the frontend and backend services.
- **Reverse Proxy:** Nginx routes frontend requests to the backend API.

---

## 🖥️ Features

- Artist search and discovery.
- Dynamic artist pages.
- Discography browsing.
- Organized music releases (Albums, EPs, and Singles).
- Album details and track listings.
- Music playback.
- Lyrics integration through LRCLIB.
- Support for synchronized LRC lyrics when available.
- Individual music downloads.
- Full-album downloads.
- Individual track progress during album downloads.
- Download notifications for progress, success, and errors.
- Dismissible download notifications.
- Responsive interface and client-side navigation.

---

## 🐳 Running with Docker

### Prerequisites

- Docker
- Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/johnabyner/johnMusic.git
cd johnMusic
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=3333
FRONTEND_URL=http://localhost:5173
VITE_API_URL=/api
```

| Variable | Description |
|---|---|
| `PORT` | Backend server port. |
| `FRONTEND_URL` | Frontend URL used for CORS configuration. |
| `VITE_API_URL` | Backend API base path used by the frontend. |

### 3. Build and start the application

```bash
docker compose up -d --build
```

### 4. Access JohnMusic

Open the `FRONTEND_URL` configured in your `.env` file in your browser.

For example:

```text
http://localhost:5173
```

### Useful Docker Commands

**View container logs:**

```bash
docker compose logs -f
```

**Stop the application:**

```bash
docker compose down
```

**Restart the application:**

```bash
docker compose restart
```

**Rebuild and restart:**

```bash
docker compose up -d --build --force-recreate
```

---

## 👨‍💻 Author

**John Abyner**

- GitHub: https://github.com/johnabyner
- LinkedIn: https://www.linkedin.com/in/johnabyner/

---

## 📄 License

This project is licensed under the MIT License.
