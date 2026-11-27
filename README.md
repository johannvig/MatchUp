# MatchUp

[![License](https://img.shields.io/badge/license-MIT-green)]()

## Description

**MatchUp** is a web application designed for booking sports facilities and organizing tournaments at the Université du Québec à Chicoutimi (UQAC). It centralizes booking workflows previously handled by phone or in person, providing a modern, 24/7 accessible interface for students, staff, and external visitors.

<img width="906" height="645" alt="Capture d&#39;écran 2026-11-27 103728" src="https://github.com/user-attachments/assets/32fd7629-a51d-4181-86b9-9f0837f2d38f" />
<img width="920" height="642" alt="Capture d&#39;écran 2026-11-27 103755" src="https://github.com/user-attachments/assets/f77e3208-8275-4858-a1f6-0fd621f1c8c1" />


## Key Features

- **Online Court Booking**  
  Real-time availability lookup and instant time slot confirmation.  
- **Tournament Organization**  
  Tournament creation, management, registration tracking, and rule configuration.  
- **Personal Account**  
  Booking history and profile management.  
- **Matchmaking & Team Management**  
  Posting open match listings and forming teams based on sport preferences.  
- **Notifications & Reminders**  
  Automated booking confirmations, match alerts, and reminders.  
- **Admin Dashboard**  
  Facility occupancy analytics, user account management, and a global event calendar.  

## Tech Stack

- **Frontend:** [Next.js](https://nextjs.org/) + [Tailwind CSS](https://tailwindcss.com/)  
- **Backend:** [Flask](https://flask.palletsprojects.com/) (Python)  
- **Database:** PostgreSQL  
- **Containerization:** Docker & Docker Compose  
- **CI/CD:** GitHub Actions  
- **Authentication:** JWT + Secure Cookies  
- **Hosting:** Vercel (frontend) / Heroku or VPS (backend)

## Architecture

```text
┌─────────────┐    HTTP    ┌──────────────┐    SQL    ┌───────────────┐
│  Next.js    │──────────▶│  Flask API   │─────────▶│  PostgreSQL   │
│  (UI/SSR/SSG)│◀─────────│  (Routes,    │◀─────────│  (Data Store) │
└─────────────┘   fetch   │  Services,   │   ORM    └───────────────┘
                         │  Models)     │
                         └──────────────┘
