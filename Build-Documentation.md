
## Build Documentation

This project is designed to run seamlessly using **Docker**. Below are instructions for both Docker-based and local builds. Make sure to set up environment variables correctly for both frontend and backend.

---

### Build with Docker (Recommended)

#### Prerequisites

* [Docker](https://www.docker.com/)
* [Docker Compose](https://docs.docker.com/compose/)

#### Steps

1. **Clone the Repository**

```bash
git clone https://github.com/amosproj/amos2025ss03-route-planning-app.git
cd amos2025ss03-route-planning-app
```

2. **Set Up Environment Variables**

Create the following files:

* `frontend/.env`
* `backend/.env`

Example contents:

```env
# frontend/.env
VITE_API_URL=http://localhost:8080
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# backend/.env
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB=0
```

> Replace `your_google_maps_api_key` with your actual Google Maps API key.

3. **Build and Start Containers**

```bash
docker-compose up --build
```

4. **Access the Applications**

* Frontend: [http://localhost:3000](http://localhost:3000)
* Backend: [http://localhost:8080](http://localhost:8080)

---

### Optional: Local Build (Without Docker)

#### Frontend

```bash
cd frontend
npm install
npm run dev
```

Visit: [http://localhost:3000](http://localhost:3000)

#### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate     # or venv\Scripts\activate on Windows
pip install -r requirements.txt
uvicorn app:app --reload --port 8080
```

Visit: [http://localhost:8080](http://localhost:8080)

---

### Frontend Production Build (Locally)

```bash
cd frontend
npm run build
```

* Output: `frontend/dist/`
* Can be deployed to any static host or CDN

---
