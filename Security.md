# Security

This section explains how *MeMantra* ensures robust security through strong authentication, data protection, input validation, secure dependency management, and thorough code reviews.

---

## Authentication & Authorization
**Definition:** Managing who accesses the system and their permissions.

Our token-based approach includes:
- Secure password hashing with **argon2**.
- User authentication via short-lived **JWTs**; refresh tokens are regularly rotated.
- OAuth sign-in using **Google and Apple** with PKCE for mobile security.
- Tokens securely stored in **Expo SecureStore** (device keystore), never in plain text.
- Role-based access (`user`, `moderator`, `admin`) enforced on **Express** routes and database queries.

These methods protect credentials, reduce token theft risk, and enable precise access control.

---

## Data Protection
**Definition:** Safeguarding data in transit and at rest.

Our data protection includes:
- Encrypting all API traffic with **HTTPS/TLS** and secure headers.
- Securing database connections with TLS.
- Encrypted volumes for **PostgreSQL, Redis, and MinIO**; MinIO buckets are private and accessed via pre-signed URLs.
- Validating and sanitizing uploaded files before storage.
- Storing sensitive local data in **Expo SecureStore**.
- Encrypting and routinely testing backups for recovery.

These measures prevent data leaks and block unauthorized access.

---

## Input Validation & Sanitization
**Definition:** Ensuring all user and external input is safe and properly formatted.

We:
- Validate requests with **Zod** schemas.
- Restrict and sanitize file uploads by MIME type and size, removing metadata.
- Use middleware for secure headers, brute-force rate limiting, and CORS restrictions.

These safeguards reduce injection, spam, and denial-of-service risks.

---

## Dependency Scanning
**Definition:** Regularly checking third-party libraries for vulnerabilities.

Our practices include:
- **[Dependabot](https://github.com/MeMantraa/MeMantra/security/dependabot)** for scanning npm packages and GitHub Actions.
- Running `pnpm audit` in CI to block high-risk issues.
- Enforcing **branch protection** so only reviewed code reaches `main`.

These steps reduce supply-chain risks and accelerate vulnerability patching.

---

## Code Review Security Checklist
All pull requests are checked for:
- Proper authentication and access control.
- Safe handling of user input and files.
- No secrets or personal data in code/logs.
- Approved, monitored dependencies.
- Up-to-date tests.
- Code quality, linting, and type checks.
- Code Scanning done through [CodeQL](https://github.com/MeMantraa/MeMantra/security/code-scanning) and [SonarQube](https://sonarcloud.io/project/overview?id=MeMantraa_MeMantra)

This process embeds security in our workflow and prevents issues from reaching production.

### Release 1
As of release 1 a multitude of security issues were identified and addressed with the use of SonarQube (Static Analysis) and CodeQl. Here is a image of the current open issues:
<img width="800"  alt="image" src="https://github.com/user-attachments/assets/a884733d-48c0-4c7a-8671-e694605e2d42" />

In contrast to the closed issues:
<img width="800" alt="image" src="https://github.com/user-attachments/assets/e92563bb-e5ff-4cc5-8bf0-4e4631647037" />

As it can be observed we focused more and fixing any High severity issues.

### Release 2
<img width="1069" height="388" alt="image" src="https://github.com/user-attachments/assets/b8b6f6e9-64a1-482e-a250-0f91decbcfde" />

<img width="1091" height="521" alt="image" src="https://github.com/user-attachments/assets/4bf28043-0a66-49a2-ba89-fdc76bcbfc5c" />

The logged bug solution is conflicting with the other depedencies versions which requires a web of version debugging which unrealistic by the deadline for release 2.  

https://github.com/expo/expo/issues/41397
