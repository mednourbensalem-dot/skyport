# SkyPort Security Module

This document describes how authentication and authorization work in SkyPort, which files implement it, and how to verify it.

## Scope

The operations console (`/api/admin/**`) is protected with **stateless JWT authentication** in the gateway. Browsing flights and booking tickets stay public by design.

## Files

| File | Responsibility |
|---|---|
| `gateway/.../SecurityConfig.java` | Security filter chain, route rules, BCrypt encoder, in-memory admin user |
| `gateway/.../JwtAuthFilter.java` | Reads the `Authorization: Bearer <token>` header and sets the security context |
| `gateway/.../JwtService.java` | Creates and validates HS256 tokens (1 hour lifetime) |
| `gateway/.../AuthController.java` | `POST /api/auth/login`, `GET /api/auth/me`, `POST /api/auth/refresh` |
| `gateway/.../AdminController.java` | Protected endpoints `GET /api/admin/stats` and `/api/admin/ping` |
| `gateway/.../JwtServiceTest.java` | Unit tests: token round trip and tampered-token rejection |
| `gateway/src/main/resources/static/app.js` | Login form, token kept in `sessionStorage`, `Authorization` header on admin calls |
| `docker-compose.yml` | `ADMIN_PASSWORD` and `JWT_SECRET` environment variables |

## How it works

1. The browser sends the username and password to `POST /api/auth/login`.
2. Spring's `AuthenticationManager` checks them against a single in-memory user, `admin`, whose password is stored as a **BCrypt** hash.
3. On success the gateway returns a signed **JWT** (HS256, 3600 seconds) carrying the subject and role.
4. The browser stores the token in `sessionStorage` (cleared when the tab closes) and sends it as `Authorization: Bearer <token>`.
5. `JwtAuthFilter` validates the token on every request. An invalid or expired token leaves the request unauthenticated, so the protected route answers **401**.
6. No server session is created (`SessionCreationPolicy.STATELESS`), so CSRF protection is disabled, which is appropriate for header-based bearer tokens.

## Route rules

| Route | Access |
|---|---|
| `/api/auth/login` | Public |
| `/api/auth/me`, `/api/auth/refresh` | Valid token required |
| `/api/admin/**` | Role `ADMIN` required |
| Everything else (flights, telemetry, bookings, seats, fares, events) | Public |

## Configuration

| Variable | Purpose | Default in `docker-compose.yml` |
|---|---|---|
| `ADMIN_PASSWORD` | Password of the `admin` user | `skyport-admin` (development only) |
| `JWT_SECRET` | HMAC signing key (use a long random value) | development placeholder |

If `ADMIN_PASSWORD` is empty a random password is generated and logged at startup. If `JWT_SECRET` is empty a random key is used and tokens stop working after a restart. Change both values before any public deployment.

## Verify it

Start the stack with `docker compose up --build`, then:

```shell
# 1. No token -> 401
curl -i http://localhost:8080/api/admin/stats

# 2. Wrong password -> 401
curl -i -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"wrong"}'

# 3. Log in and copy the token from the response
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"skyport-admin"}'

# 4. Use the token -> 200
curl -H "Authorization: Bearer <token>" http://localhost:8080/api/admin/stats
```

Run the unit tests (see the README for the proto copy step):

```shell
mvn -f gateway/pom.xml test
```

## Other protections in the project

- SOAP request values are XML-escaped, and the SOAP response parser disables DOCTYPE declarations and enables secure processing (XXE protection).
- Booking inputs are validated in both the gateway and the booking service.
- The database port is not published outside the Compose network.

## Known limitations

- Booking lookup, cancel and check-in are public; knowing an e-mail or booking reference is enough.
- Only one hard-coded admin user exists; there are no passenger accounts or user registration.
- Traffic is plain HTTP and plaintext gRPC (no TLS).
- Login attempts are not rate-limited.
- Back-end ports 8081 (SOAP) and 9090 (gRPC) are published to the host and have no authentication of their own.
