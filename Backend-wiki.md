

# Project Overview
This repository contains the backend REST API for our social media application FOMO. The backend is built with Spring Boot and exposes endpoints used by the frontend to handle core features such as user accounts, authentication, and posts.

## Tech Stack
* Spring Boot
* SupaBase (Postgres) Database
* JWT Authentication
* Swagger/OpenApi (Api Documentation and endpoint testing) 

## Architecture
* Frontend (React) sends HTTP requests to this backend.
* Backend validates input + JWT tokens then performs business logic and reads/writes to Supabase Postgres.
* Backend returns JSON responses (success or error).

