# Kurbağ: Professional Career Network

Kurbağ is a LinkedIn-style professional networking web app. People can build a career profile, connect with others, share posts, apply for jobs, follow career-expert blogs, join events and message each other. Organizations and recruiters post jobs and review applicants, and admins get analytics reports on the platform.

It was built as the term project for **CS353 Database Systems** at Bilkent University (Spring 2023). The focus is the database: a relational schema designed from an E/R model, with triggers, views and analytical SQL queries behind a React + Flask web app.

## Features

**Regular users**
- Sign up and log in (passwords hashed with bcrypt)
- Profile with work experience, education and skills
- Connect with other users, follow organizations, search people, companies and schools
- Feed of posts from your network; create and like posts
- Browse and filter job openings by location, type, skill, etc., and apply through a multi-step application with CV upload
- Browse, read, like and comment on career-expert blogs
- Create events and register for them, with an optional attendance limit
- Direct messaging and notifications

**Career experts**
- Apply to become a career expert by uploading a certificate; existing experts approve applications
- Write and manage blog posts with tags

**Organizations (companies and institutions) and recruiters**
- Create an organization page and manage its employees
- Promote employees to recruiters
- Post job openings, review applications, and browse a CV pool of applicants

**Admins**
- Separate admin login
- Analytics dashboard, for example job-type counts by location, skill and date range, the most liked authors, and the organizations receiving the most applications
- Run custom SQL queries against the database

## Database design

- **27 tables** covering users, organizations, jobs, posts, blogs, events, CV components and the many-to-many relationships between them
- **Specialization (ISA) hierarchies:** `User → Person → Regular_User / Recruiter / Career_Expert`, `User → Organization → Company / Institution`, and `CV_Component → Work_Experience / Education`
- **Triggers** keep counters consistent: post like counts, connection counts on connect and disconnect, and remaining event capacity on registration
- **Views and aggregate queries** (`GROUP BY`, nested subqueries, `CASE` aggregation) power the admin reports

The schema is created and seeded automatically on server startup (`server/rds_db.py`).

### E/R diagram

![E/R diagram](docs/er-diagram.png)

### Report

The project proposal covers the problem statement, functional and non-functional requirements, the E/R model and the relational schema: [docs/project-proposal-report.pdf](docs/project-proposal-report.pdf)

## Tech stack

| Layer    | Technology |
|----------|------------|
| Frontend | React 18, React Router, React Bootstrap, Firebase Storage (file uploads) |
| Backend  | Python, Flask, flask-mysqldb, PyMySQL, bcrypt |
| Database | MySQL (originally hosted on AWS RDS) |
| Tooling  | Docker, Docker Compose |

## Project structure

```
├── client/                 # React frontend
│   └── src/
│       ├── layouts/        # Pages (home, jobs, blogs, profile, admin, analysis, …)
│       ├── components/     # Cards, nav bars, modals
│       └── utils/request.js
├── server/                 # Flask REST API
│   ├── app.py              # API endpoints
│   ├── rds_db.py           # Table creation, triggers, seed data
│   └── schema.sql
├── docs/                   # Proposal report and E/R diagram
└── docker-compose.yaml
```

## Running locally

**Requirements:** a MySQL 8 server, Python 3.9+, and Node.js.

1. Create an empty database:
   ```sql
   CREATE DATABASE kurbagdb;
   ```
2. Configure the connection. Copy `.env.example` to `.env` and fill in your MySQL details.
3. Start the backend. It creates the tables, triggers and seed data on startup and listens on port 8080:
   ```bash
   cd server
   pip install -r requirements.txt flask-cors
   export $(grep -v '^#' ../.env | xargs)
   python app.py
   ```
4. Start the frontend, which runs at <http://localhost:3000>:
   ```bash
   cd client
   npm install
   npm start
   ```

Or, with Docker, run `docker compose up --build` after creating `.env`.

> **Note:** This is a course project and not production-ready. For example, the admin page can run arbitrary SQL queries. File uploads use a Firebase Storage bucket from the original deployment, so you need to set up your own bucket in `client/src/App.js` for uploads to work.

## Team

CS353 Section 2, Group 12:

- Hazal Aksu
- Ömer Oktay Gültekin
- İpek Öztaş
- Barış Tan Ünal
- Mert Ünlü

Instructor: Özgür Ulusoy · TA: Zülal Bingöl

The commit history is preserved from the team's original repository, [MrKty/kurbag](https://github.com/MrKty/kurbag).

## License

[MIT](LICENSE)
