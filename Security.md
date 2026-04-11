# Security

## Plan

MeMantra's security plan covers **authentication**, **transport**, **input validation**, **dependency hygiene**, and **code review**. Our goal is defense in depth: protect user credentials, encrypt data in transit, validate every request, and catch vulnerabilities before they reach `main`.

## Authentication & Authorization

- **Password hashing** — `bcryptjs` with per-user salts; never store plain text
- **JWT tokens** — signed with a server-side `JWT_SECRET`; short expiry for access tokens
- **OAuth** — Google Sign-In, verified server-side via `google-auth-library`
- **Credential storage on device** — `expo-secure-store` (iOS Keychain / Android Keystore)
- **Password reset** — short-lived one-time codes stored in `PasswordResetToken`
- **Email verification** — short-lived codes stored in `EmailVerificationToken`
- **Role-based access** — `User` and `Admin` roles; admin endpoints require an admin record

## Data Protection

- **Transport** — all API traffic enforced over HTTPS/TLS
- **Database** — Neon connections use TLS
- **Sensitive device data** — only in `expo-secure-store`
- **User safety** — message reporting (`MessageReport`), blocking (`UserBlock`), and moderation endpoints with admin-only access

## Input Validation & HTTP Hardening

- **Zod** schemas validate request bodies and query parameters on every endpoint
- **helmet** sets secure HTTP headers including a strict CSP
- **cors** restricts origins via `ALLOWED_ORIGINS`
- **express-rate-limit** throttles API routes (10k requests per 15-minute window)
- **Body size limits** — 10 MB JSON and URL-encoded limits

## Dependency & Code Scanning

- **Dependabot** — automated vulnerability alerts for npm and GitHub Actions
- **CodeQL** — static security analysis on every push and PR
- **SonarQube / SonarCloud** — code quality and security smell detection
- **Branch protection** — PRs to `main` require passing CI and approval

## Code Review Checklist

Pull requests are evaluated for:
- Proper auth and authorization checks
- Safe input handling with Zod validation
- No secrets in code
- Approved dependencies
- Adequate tests and coverage
- Passing SonarQube, ESLint, and TypeScript checks
