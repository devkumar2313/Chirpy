# Chirpy 🐦

A lightweight, robust RESTful API built entirely in Go, serving as the backend for a Twitter-like social network.

## What it does

Chirpy provides the core backend infrastructure for a social media application. It handles everything from secure user registration and authentication to posting and retrieving "chirps" (short messages). 

**Key Features:**
*   **User Authentication:** Secure login system using Argon2id password hashing, short-lived JWT access tokens, and long-lived database-backed refresh tokens.
*   **Chirp Management:** Full CRUD operations for chirps with automatic profanity filtering.
*   **Database Integration:** Fully integrated with PostgreSQL using `sqlc` for type-safe database queries and `goose` for schema migrations.
*   **Webhook Processing:** Secure, API-key authenticated webhook endpoints for processing third-party events (like "Chirpy Red" premium upgrades via Polka).
*   **Admin Metrics:** Built-in server health and metrics tracking endpoints.

## Why you should care

This project demonstrates how to build a production-ready backend in Go **without** relying on heavy, bloated web frameworks. By sticking primarily to the Go standard library (`net/http` on Go 1.22+), it showcases a deep understanding of core HTTP concepts, middleware chaining, request routing, and secure API design. 

It serves as a clean architectural example of connecting a Go server to a PostgreSQL database using modern tooling (`sqlc` + `goose`) rather than an ORM, resulting in highly performant and predictable database interactions.

## How to install and run

### Prerequisites
*   [Go](https://golang.org/doc/install) (version 1.22 or higher)
*   [PostgreSQL](https://www.postgresql.org/download/) installed and running
*   [Goose](https://github.com/pressly/goose) for database migrations

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/chirpy.git](https://github.com/yourusername/chirpy.git)
   cd chirpy
   ```

2. **Set up the database:**
Ensure your local PostgreSQL server is running and create a database named `chirpy`:
   ```bash
    psql -U postgres -c "CREATE DATABASE chirpy;"
   ```

3. **Set up the environment variables:**
Create a `.env` file in the root directory and add the following keys:
   ```json
    DB_URL="postgres://postgres:postgres@localhost:5432/chirpy?sslmode=disable"
    PLATFORM="dev"
    JWT_SECRET="generate-a-random-64-character-string-here"
    POLKA_KEY="f271c81ff7084ee5b99a5091b42d486e"
   ```
(Note: You can generate a random secret for your JWT by running openssl rand -base64 64 in your terminal).

4. **Run database migrations:**
Navigate to the schema directory and run Goose to set up your tables:
   ```bash
    cd sql/schema
    goose postgres "postgres://postgres:postgres@localhost:5432/chirpy?sslmode=disable" up
    cd ../..
   ```

5. **Start the server:**

   ```bash
   go run .
   ```