# RISE Habit Tracker
 
 RISE is a full-stack habit tracker focused on consistency and progression. It combines a React front end with a Flask API to help users track daily habits, maintain streaks, and visualize progress over time.
 
 This repository is a **clean, portfolio-oriented copy** prepared for my GitHub account.
 
 ## Features
 
 - **Habit / task tracking** for daily routines
 - **User accounts & authentication**
 - **Streaks and progress feedback**
 - **Profile & community sections**
 - **Responsive UI** built with React
 
 ## Tech stack
 
 - **Frontend**: React (Vite)
 - **Backend**: Python, Flask
 - **Database / ORM**: SQLAlchemy + Alembic migrations
 - **Package management**:
   - Backend: Pipenv
   - Frontend: npm
 
 ## Local development
 
 ### Prerequisites
 
 - Python 3.10+
 - Node.js 20+
 - Pipenv
 - A database (PostgreSQL recommended, SQLite also works)
 
 ### Backend setup (Flask API)
 
 1. Install dependencies:
 
 ```sh
 pipenv install
 ```
 
 2. Create environment file:
 
 ```sh
 cp .env.example .env
 ```
 
 3. Configure `DATABASE_URL` inside `.env`.
 
 Examples:
 
 ```txt
 # SQLite
 DATABASE_URL=sqlite:////tmp/test.db
 
 # Postgres
 DATABASE_URL=postgres://username:password@localhost:5432/example
 ```
 
 4. Run migrations:
 
 ```sh
 pipenv run migrate
 pipenv run upgrade
 ```
 
 5. Start the backend:
 
 ```sh
 pipenv run start
 ```
 
 ### Frontend setup (React)
 
 In a second terminal:
 
 ```sh
 npm install
 npm run start
 ```
 
 ## Screenshots
 
 <details>
 <summary>View screenshots</summary>
 
 ### Dashboard / Daily view
 
 ![Dashboard daily view](docs/screenshots/daily-view.png)
 
 ### Home / Categories
 
 ![Home categories](docs/screenshots/home-page-4.png)
 
 ### Create a task
 
 ![Task creation modal](docs/screenshots/task-creation-center.png)
 
 ### Profile
 
 ![Profile view](docs/screenshots/profile-view.png)
 
 ### Community / Leaderboard
 
 ![Community leaderboard](docs/screenshots/leaderboard-center.png)
 
 ### Stats
 
 ![Stats](docs/screenshots/stat-center.png)
 
 </details>
 
 ## Deployment
 
 This project includes configuration files intended for deployments (for example, Render). You can adapt environment variables and database settings to your hosting provider.
 
 ## Attribution
 
 This portfolio repository is based on the open-source project:
 
 - https://github.com/Bordigon/rise-app
