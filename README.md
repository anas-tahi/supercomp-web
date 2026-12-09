# SuperComp Web 🛒

> Compare grocery prices across **Mercadona, Lidl, Carrefour and Alcampo** and find the cheapest supermarket for your whole shopping list. Built as a **microservices** application with Docker, automated tests and CI/CD. Developed for the Cloud Computing course (Máster en Ingeniería Informática, ETSIIT, Universidad de Granada).

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

</div>

> 📱 There is also an Android version of this app: [supercomp-android-app](https://github.com/anas-tahi/supercomp-android-app)

---

## ✨ Features

- 🔍 **Product search** with autocomplete
- ⚖️ **Compare a single product** across the four supermarkets and see the cheapest option
- 🧾 **Compare a full shopping list**, with quantities. The app calculates the total per supermarket, counts missing items and recommends the best one
- ⭐ **Favorites / wishlist** and saved **shopping lists**
- 💬 **Comments** on products
- 🗺️ **Map** to locate nearby stores (Leaflet)
- 🔐 **Register and login** with JWT and hashed passwords (bcrypt)
- 🌍 **Multi-language** interface, plus light and dark **themes**
- 👤 User profile, settings and a built-in user guide

---

## 🏗️ Architecture

The system is split into independent services, each in its own Docker container:

```
                    ┌──────────────────────┐
                    │   React frontend     │  :3000
                    └──────────┬───────────┘
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
 ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
 │  auth-service   │  │ product-service │  │ comment-service │
 │  :4000          │  │ :5000           │  │ :6060           │
 │  JWT · users ·  │  │ search · compare│  │ product comments│
 │  shopping lists │  │ wishlist        │  │                 │
 └────────┬────────┘  └────────┬────────┘  └────────┬────────┘
          └────────────────────┼────────────────────┘
                               ▼
                    ┌──────────────────────┐
                    │  MongoDB 7.0         │  volume: mongo-data
                    └──────────────────────┘
```

| Container | Responsibility |
|---|---|
| `mongo` | Data persistence (named volume `mongo-data`) |
| `auth-service` | Registration, login, JWT and shopping lists |
| `product-service` | Product catalogue, search, price comparison and wishlist |
| `comment-service` | User comments |
| `frontend` | React user interface |

Health checks and `depends_on` conditions make the backend services wait until MongoDB is ready.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, React Router, Axios, Leaflet, Framer Motion |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB |
| Auth | JWT, bcryptjs |
| Logging | Winston, Morgan |
| Testing | Jest, Supertest |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions, GitHub Container Registry |
| Deployment | Render |

---

## 🧪 Testing and CI/CD

- **Unit and integration tests** with Jest and Supertest for every backend service: price comparison, cheapest-product search, name normalization, login and registration, including edge cases.
- **GitHub Actions** runs the tests of all three services on every push and pull request.
- A second workflow **builds the Docker images**, publishes them to **GitHub Container Registry** and starts the whole cluster to test the endpoints.

---

## 🚀 Run locally

Requirements: Docker and Docker Compose.

```bash
git clone https://github.com/anas-tahi/CC-25-26-AnasTahir.git
cd CC-25-26-AnasTahir

# Create a .env file in each backend service (see .env.example)
#   MONGO_URI=mongodb://mongo:27017/supercomp
#   JWT_SECRET=your_secret

docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Auth API | http://localhost:4000 |
| Product API | http://localhost:5000 |
| Comment API | http://localhost:6060 |

Run the tests of one service:

```bash
cd Hito4/backend/product-service
npm install
npm test
```

---

## 📡 Main API endpoints

| Method | Route | Description |
|---|---|---|
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Log in and receive a JWT |
| `GET` | `/products?search=` | Autocomplete search |
| `GET` | `/products/compare/:name` | Cheapest option plus all matches for one product |
| `GET` | `/products/compare-all` | Cheapest option for every product |
| `POST` | `/compare-list` | Total per supermarket for a shopping list |

---

## 📁 Project structure

```
├── compose.yaml
├── .github/workflows/       # CI (tests) and Docker publish
└── Hito4/
    ├── backend/
    │   ├── auth-service/
    │   ├── product-service/
    │   └── comment-service/
    ├── frontend/            # React app
    └── render.yaml          # Render deployment
```

The `Hito 1` to `Hito 5` folders document each milestone of the course.

---

## 👨‍💻 Author

**Anas Tahir**, Máster en Ingeniería Informática, Universidad de Granada · [github.com/anas-tahi](https://github.com/anas-tahi)
