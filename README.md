# MovieLover

A normalized movie platform database with a RESTful API, built with **MySQL** and **Flask**. MovieLover models a highly connected movie domain (movies, studios, genres, themes, languages, cast, crew, posters) and exposes it through a JWT-secured REST API with CRUD operations and reporting/analytics endpoints.


## Problem & Motivation

Movie platforms need to store highly connected data — movies, studios, genres, languages, cast, crew, posters, and more. Keeping this in loosely structured or duplicated tables makes updates inconsistent, queries slow, and reporting (e.g., "top studios," "movies with no cast," "above-average ratings") painful. MovieLover solves this with a normalized relational schema and a REST API layer on top.

## Features

- A **normalized relational database** (3NF) modeling the movie domain with clear constraints.
- A **RESTful API** (Flask + raw SQL) supporting full CRUD for core entities.
- **JWT-based authentication** protecting sensitive endpoints.
- **Reporting/analytics queries** demonstrating complex JOINs, aggregation, and nested queries.
- **Swagger UI** for interactive API exploration and testing.

## Why This Data Model Is Non-trivial

The domain contains multiple relationship types, all modeled explicitly with junction tables and foreign-key constraints:

- **Many-to-Many (N:M):** movies–genres, movies–themes, movies–languages, movies–actors, movies–crew.
- **One-to-Many (1:N):** a studio can produce many movies; a country can be the origin of many movies.
- **One-to-One (1:1):** each movie can be associated with a single poster.

## Data Model

### Core entities

| Table | Key fields (excerpt) | Role |
|---|---|---|
| `MOVIES` | `movie_id`, `movie_name`, `movie_date`, `tagline`, `movie_length`, `movie_rating` | Core entity |
| `ACTORS` | `actor_id`, `actor_name`, `actor_role` | Core entity |
| `CREW` | `crew_id`, `crew_role`, `crew_name` | Core entity |
| `STUDIOS` | `studio_id`, `studio_name` | Core entity |
| `GENRES` | `genre_id`, `genre_name` | Core entity |
| `THEMES` | `theme_id`, `theme_name` | Core entity |
| `LANGUAGES` | `language_id`, `language_name` | Core entity |
| `COUNTRIES` | `country_id`, `country_name` | Core entity |
| `POSTERS` | `poster_id` | Core entity |
| `USERS` | `user_id`, `role` | Authentication |

### Relationship / junction tables

| Table | Key fields | Links |
|---|---|---|
| `ACTS_IN` | `actor_id`, `movie_id` | Actors ↔ Movies |
| `WORKS_ON` | `crew_id`, `movie_id` | Crew ↔ Movies |
| `HAS_GENRE` | `genre_id`, `movie_id` | Genres ↔ Movies |
| `HAS_THEME` | `theme_id`, `movie_id` | Themes ↔ Movies |
| `HAS_LANGUAGE` | `language_id`, `movie_id` | Languages ↔ Movies |
| `PRODUCED_BY` | `studio_id`, `movie_id` | Studios → Movies |
| `ORIGIN_COUNTRY` | `country_id`, `movie_id` | Countries → Movies |
| `HAS_POSTER` | `poster_id`, `movie_id` | Poster ↔ Movie (1:1) |

### Normalization (3NF)

- Each entity is represented once (no duplicated attributes across tables).
- Non-key attributes depend on the key, the whole key, and nothing but the key.
- All N:M relations are resolved with dedicated junction tables (e.g., `HAS_GENRE`, `ACTS_IN`), preventing repeating groups.

This reduces redundancy, simplifies updates, and improves long-term scalability.

## Tech Stack

- **Database:** MySQL (foreign keys enabled for referential integrity)
- **Backend:** Flask, with modular blueprints per domain area and a shared MySQL connector (`db_config.py`)
- **Auth:** `flask-jwt-extended` (JWT access tokens), passwords hashed with `bcrypt`
- **Config:** `python-dotenv` for environment variables
- **Docs:** Swagger UI, served at `/swagger`, loading an OpenAPI spec from `/static/swagger.json`
- **Data access:** raw SQL with parameterized queries (SQL-injection safe), explicit transaction commits

## Project Structure (conceptual)

```
├── app.py                # Flask app entrypoint, registers blueprints
├── db_config.py           # Shared MySQL connector configuration
├── schema.sql              # Database schema (tables, constraints)
├── movie_routes.py         # Movie CRUD + relationship linking endpoints
├── (actor/crew/genre/...)_routes.py   # CRUD blueprints for other entities
├── static/swagger.json     # OpenAPI specification for Swagger UI
└── .env                     # DB credentials & JWT secret (not committed)
```

## How to Run

1. **Install dependencies (core):**
   ```bash
   pip install flask flask-jwt-extended mysql-connector-python python-dotenv bcrypt flask-swagger-ui
   ```
2. **Create the MySQL database** and run `schema.sql` to set up all tables and constraints.
3. **Seed the database** (optional but recommended for demo/report queries) by running the provided INSERT scripts — sample data is included for studios, countries, and all other core/relationship tables (5–6 representative records each).
4. **Create a `.env` file** with your DB credentials, used by `db_config.py`:
   ```
   DB_HOST=localhost
   DB_USER=your_user
   DB_PASSWORD=your_password
   DB_DATABASE=movie_platform
   JWT_SECRET_KEY=your_secret
   ```
5. **Start the API:**
   ```bash
   python app.py
   ```
6. Open Swagger UI at `http://localhost:<port>/swagger` to explore and test the endpoints interactively.

## CRUD Operations

- **Create:** Add movies, actors, crew, genres, studios, etc.
- **Read:** List all movies (with aggregated genres/actors/themes via JOINs and `GROUP_CONCAT`), retrieve a movie by ID, list lookup tables.
- **Update:** Modify movie attributes (rating, description, length), or update people/metadata.
- **Delete:** Remove records while respecting foreign-key constraints (junction rows are handled first or cascaded).

### Example: Creating a Movie (API-side)

The movie creation endpoint inserts a base movie record, then links optional studio/country/poster via relationship tables:

```python
# 1) Insert base movie
cursor.execute('''
    INSERT INTO movies (movie_name, movie_date, tagline, movie_description,
                         movie_length, movie_rating)
    VALUES (%s, %s, %s, %s, %s, %s)
''', (movie_name, movie_date, tagline, movie_description, movie_length, movie_rating))
movie_id = cursor.lastrowid

# 2) Link one-to-many / one-to-one relationships (if provided)
if studio_id:
    cursor.execute("INSERT INTO produced_by (movie_id, studio_id) VALUES (%s, %s)", (movie_id, studio_id))
if country_id:
    cursor.execute("INSERT INTO origin_country (movie_id, country_id) VALUES (%s, %s)", (movie_id, country_id))
if poster_id:
    cursor.execute("INSERT INTO has_poster (movie_id, poster_id) VALUES (%s, %s)", (movie_id, poster_id))
```

## API Endpoints (Summary)

Authentication (`POST /auth/register`, `POST /auth/login`) is public; all other listed endpoints require a `Bearer` JWT token.

| Method | Resource | Path |
|---|---|---|
| POST | Auth | `/auth/register` |
| POST | Auth | `/auth/login` |
| POST | Movies | `/movies/` |
| GET | Movies | `/movies/` |
| GET | Movies | `/movies/{id}` |
| PUT | Movies | `/movies/{id}` |
| DELETE | Movies | `/movies/{id}` |
| GET | Movies | `/movies/top-rated` |
| GET | Movies | `/movies/stats/studio-counts` |
| GET | Movies | `/movies/advanced-filter` |
| POST/GET | Actors | `/actors/` |
| PUT/DELETE | Actors | `/actors/{id}` |
| POST/GET | Crew | `/crew/` |
| PUT/DELETE | Crew | `/crew/{id}` |
| POST/GET | Genres | `/genres/` |
| PUT/DELETE | Genres | `/genres/{id}` |

Additional blueprints exist for studios, themes, languages, countries, posters, and relationship management under `/links`.

## Complex / Reporting Queries

Beyond basic CRUD, the API includes reporting-style endpoints that demonstrate nested queries, aggregation, and multi-table joins:

**1. Top rated movies**
```sql
SELECT movie_name, movie_rating
FROM movies
WHERE movie_rating > (SELECT AVG(movie_rating) FROM movies)
ORDER BY movie_rating DESC
```

**2. Studio movie counts (GROUP BY)**
```sql
SELECT s.studio_name, COUNT(pb.movie_id) as movie_count
FROM studios s
JOIN produced_by pb ON s.studio_id = pb.studio_id
GROUP BY s.studio_id, s.studio_name
HAVING movie_count > 0
ORDER BY movie_count DESC
```

**3. Movies with at least N genres (HAVING)**
```sql
SELECT m.movie_id, m.movie_name, COUNT(DISTINCT hg.genre_id) AS genre_count
FROM movies m
JOIN has_genre hg ON hg.movie_id = m.movie_id
GROUP BY m.movie_id, m.movie_name
HAVING COUNT(DISTINCT hg.genre_id) >= %s
```

**4. Above-average rating (nested query with CAST)**
```sql
SELECT movie_id, movie_name, movie_rating
FROM movies
WHERE CAST(movie_rating AS DECIMAL(3,1)) > (
    SELECT AVG(CAST(movie_rating AS DECIMAL(3,1)))
    FROM movies
)
```

**5. Advanced filter (dynamic SQL)**
```sql
SELECT m.movie_id, m.movie_name, m.movie_rating, m.movie_date, m.movie_length
FROM movies m
WHERE m.movie_name LIKE %s
  AND m.movie_rating >= %s
  AND m.movie_date BETWEEN %s AND %s
ORDER BY m.movie_rating DESC
```

## API Documentation (Swagger)

Swagger UI is available at `/swagger` and loads an OpenAPI specification from `/static/swagger.json`, providing:

- A searchable list of endpoints grouped by resource.
- Ready-to-run request templates (JSON bodies, query parameters).
- Bearer token authentication support for protected routes.


