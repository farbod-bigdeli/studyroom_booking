# StudyRoom: Layered Booking Service

A study-room booking and scheduling API written in Go, built as a layered service behind an Nginx reverse proxy. Users register, search for open rooms and book or cancel time slots. They can join a waitlist when a room is full. Admins create rooms and set their schedules.

This is one half of a comparison. The same system is also built as gRPC microservices in [studyroom_booking_microservice](https://github.com/farbod-bigdeli/studyroom_booking_microservice).

## Architecture

```mermaid
flowchart LR
    Client -->|HTTP :8080| Nginx
    Nginx -->|proxy, keep-alive| App[Go app<br/>Gin]
    App --> Mongo[(MongoDB<br/>users, rooms,<br/>bookings, waitlist)]
    App --> Redis[(Redis<br/>sessions)]
```

The code is split into layers, and each one only calls the layer below it:

| Layer | Path | Responsibility |
|---|---|---|
| HTTP handlers and middleware | `internal/http/` | Routing, request parsing, session and admin checks |
| Services | `internal/service/` | Auth, booking, waitlist and search logic |
| Repositories | `internal/repo/` | MongoDB access, plus Redis for sessions |
| Models | `internal/models/` | Shared data types |

Passwords are hashed with bcrypt (`pkg/crypto`). Sessions are stored in Redis with a 7-day expiry and sent to the client as a cookie.

## API

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/register` | none | Create an account |
| POST | `/login` | none | Log in and receive a session cookie |
| POST | `/logout` | session | End the session |
| GET | `/me` | session | Current user |
| GET | `/search?start=&end=&min_capacity=` | session | Rooms open in a time window |
| POST | `/bookings` | session | Book a room |
| DELETE | `/bookings/:id` | session | Cancel a booking |
| POST | `/waitlist` | session | Join a room's waitlist |
| POST | `/rooms` | admin | Create a room |
| GET | `/rooms` | admin | List rooms |
| POST | `/admin/rooms/:id/schedule` | admin | Set a room's schedule |

## Run

Requires Docker and Docker Compose.

```bash
docker compose up -d --build
docker compose ps
curl http://localhost:8080/        # {"ok":true,"db":"mongo","sessions":"redis"}
```

| Service | Address |
|---|---|
| API (through Nginx) | http://localhost:8080 |
| Mongo Express | http://localhost:8081 |

## Load testing

`test.sh` logs in, then runs [wrk](https://github.com/wg/wrk) against `/search` with six profiles, from 2 threads and 20 connections up to 8 threads and 300 connections, 30 seconds each. If wrk isn't installed, it uses the `williamyeh/wrk` Docker image.

```bash
./test.sh                                   # defaults
./test.sh --base http://localhost:8080 --mincap 4
```

Each profile can be changed through environment variables (`T1_T`, `T1_C`, `T1_D`, … for threads, connections and duration).
