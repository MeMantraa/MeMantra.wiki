# Missing Knowledge & Independent Learning
As fourth-year software engineering students, we have a strong foundational understanding of software development principles. Our chosen infrastructure, however, introduces several advanced tools and concepts that are new to most of us. Acknowledging these gaps upfront is a critical part of our risk mitigation strategy. Our plan is to address them through targeted, collaborative learning before they can impact our development timeline.

## Knowledge Gaps
1. Distributed System Architecture & Container Orchestration:
Our application is not a single monolith but a system of interconnected services (API, PostgreSQL, Redis, MinIO, etc.). Understanding how these services manage dependencies and recover from failures within a Docker Compose network is fundamental. Without this knowledge, we risk spending excessive time debugging "it works on my machine" issues and service connectivity problems that could halt development.

2. State Management Nuances (React Query vs. Zustand):
While we understand the individual concepts of state management, the precise separation between server cache (React Query) and global client state (Zustand) is a common source of complexity. Misusing one for the other's purpose will lead to a buggy, inconsistent user interface and unnecessary re-renders. Establishing clear team-wide conventions from the start is essential for maintaining a clean and predictable data flow.

3. Asynchronous Job Processing & Reliability (BullMQ):
Features like push notifications and image processing must be handled asynchronously to keep our API responsive. BullMQ manages this, but its operational aspects are new to us. We need to learn how to handle job failures, implement retries, and monitor queue health. If we neglect this, critical background tasks will fail silently, degrading the user experience without obvious errors.

4. Comprehensive End-to-End (E2E) Testing Strategy:
Our testing plan includes unit tests (Jest) and integration tests (Supertest), but End-to-End testing with Detox is the most complex layer. Configuring reliable, automated E2E tests for both iOS and Android simulators in our CI pipeline is a known challenge. Without a robust strategy, we cannot confidently verify complete user flows after changes, increasing the risk of production bugs.

5. Production Security Hardening:
We have selected excellent security tools, but their effectiveness lies in their configuration. We must move beyond simply installing Helmet and express-rate-limit to understanding why certain defaults are chosen, how to define a proper CORS policy, and how to securely manage secrets and tokens. A misstep in security configuration could potentially expose user data, making this a top-priority learning area.

6. Performance Monitoring & Alerting:
Setting up Prometheus and Grafana is a great start, but its real value is in proactive monitoring. We lack experience in defining which application metrics are most important (95th percentile latency, database connection pool usage) and, crucially, how to set up meaningful alerts. Without this knowledge, our monitoring dashboards will be reactive tools for post-mortems, rather than proactive systems for preventing user-facing issues.

## How We Learned
Our approach to closing these knowledge gaps is structured and evidence-based. We believe in "learning by building" and will de-risk complex technologies by creating small, focused Proof-of-Concepts (POCs) before integrating them into our main codebase.

1. POC: Local Development Environment & Service Communication
- Resources: Official Docker & Docker Compose documentation, specifically the "Networking in Compose" guide.
- Evidence of POCs / Spikes: We will create a simplified docker-compose.poc.yml file that spins up only our core infrastructure: PostgreSQL, Redis, and MinIO. The success of this spike will be a standalone Node.js script that can connect to all three services, perform a basic operation (insert, cache, upload), and tear down cleanly. This will validate our local development setup and isolate networking issues.

2. POC: State Management Convention & Data Flow
- Resources: Official React Query documentation ("Does this replace client state?"), Zustand documentation, and community blog posts on combining the two effectively.
- Evidence of POCs / Spikes: We will build a prototype feature, such as a user settings page, that demonstrates the clear separation of concerns. It will use React Query to fetch user data, React Hook Form for local form state, and Zustand for a global UI state like a theme preference. The deliverable will be a documented pattern in our CONTRIBUTING.md file for the whole team to follow.

3. POC: Reliable Notification Queue
- Resources: BullMQ "Guide" and "Bull Board" documentation for queue visualization.
- Evidence of POCs / Spikes: We will build a simple queue system that schedules a job to log a message after a delay. We will then extend this POC to simulate job failures and implement retry logic. Finally, we will integrate the Bull Board UI into our development backend to prove we can visually monitor our queues. This gives us confidence in the reliability of our background processing.

4. POC: Detox E2E Test Pipeline
- Resources: The official Expo and Detox guides for E2E testing, and community resources on configuring Detox within GitHub Actions.
- Evidence of POCs / Spikes: This is a critical spike. We will focus on getting a single E2E test (e.g., "user can log in") to run reliably not just on one developer's machine, but within our GitHub Actions CI/CD pipeline. The success metric is a passing E2E test in a pull request, which validates our entire mobile testing infrastructure.

5. POC: Security & Secrets Audit
- Resources: OWASP Top 10, documentation for helmet and express-rate-limit, and articles on JWT best practices.
- Evidence of POCs / Spikes: This spike takes the form of a collaborative audit. We will assign team members to review all security configurations and secrets management against a checklist we create from the OWASP guidelines. The outcome will be a list of actionable tasks to harden our application before any production deployment.

6. POC: Monitoring & Alerting from Day One
- Resources: Prometheus Node.js client library documentation and Grafana's "Getting Started" tutorials.
- Evidence of POCs / Spikes: We will instrument a simple "hello world" Express server with Prometheus metrics. We will then set up a Grafana dashboard to display these metrics and, most importantly, configure a single, functional alert (e.g., "high error rate") that sends a notification to our team's Discord channel. This proves our entire monitoring stack is operational.
