# Cloud Drive (cct)

> Self-hosted personal cloud storage with Google-Drive-style file management, built with **Spring Boot 3 (Java 21)** and **React 18**.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white)

## Features

**Security**
- Registration and login with BCrypt hashing and stateless JWT
- Per-user isolated storage with path-traversal (CWE-22) protection
- 500 MB default quota with category breakdown (documents, images, video, audio, code, archives, other)

**File management**
- Folder tree with breadcrumbs and 8 folder colours
- Multi-file drag-and-drop upload; create `.txt`, `.md`, `.js`, `.html`, `.json` files in place
- Folder and multi-select **ZIP streaming** downloads
- **Version history** with one-click rollback
- In-browser code / Markdown editor
- Previews for images, video, audio and PDF
- **Recycle bin** with restore and permanent delete
- **Public expiring share links** and user-to-user sharing (VIEW / EDIT)
- Audit activity log

## Architecture

```mermaid
flowchart LR
    UI[React + Vite + Tailwind] -->|REST /api, JWT| API[Spring Boot]
    API --> SEC[Spring Security]
    API --> JPA[Spring Data JPA] --> H2[(H2 database)]
    API --> FS[(Per-user file storage)]
```

## Project structure

```
cct/
├── backend/                 # Spring Boot (Maven)
│   └── src/main/java/com/clouddrive/
│       ├── controller/  service/  repository/  entity/  dto/
│       ├── security/    config/   storage/
├── src/                     # React frontend (components, hooks, services, utils)
├── server/storage/          # storage adapters (TypeScript)
├── tests/                   # storage tests
├── docs/                    # Google Cloud deployment and reCAPTCHA guides
├── start.sh, start-drive.bat, start-drive.ps1, stop.sh
└── .env.example
```

## Quick start

**Windows:** double-click `start-drive.bat`, or run `.\start-drive.ps1`.
**Linux / macOS:** `./start.sh` (stop with `./stop.sh`).

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8080/api |
| H2 console | http://localhost:8080/h2-console |

Default admin: `admin` / `admin123` (override with `ADMIN_PASSWORD` in `.env`), or register a new account on the login screen.

> Change the default admin password before exposing the app to a network.

## Deployment

Step-by-step guides are in [`docs/`](docs): [Google Cloud deployment](docs/GOOGLE_CLOUD_DEPLOYMENT_GUIDE.md), [reCAPTCHA setup](docs/GOOGLE_CLOUD_RECAPTCHA_GUIDE.md) and [deploying without billing](docs/GOOGLE_CLOUD_WITHOUT_BILLING_GUIDE.md).

## License

MIT, see [LICENSE](LICENSE).
