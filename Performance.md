# Performance

## Plan

MeMantra prioritizes fast, responsive UX on mid-range mobile devices and minimal latency at the API layer. Our plan combines **client-side caching**, **server-side caching**, **background job offloading**, and **custom monitoring** to keep perceived latency low.

## Frontend Optimization

- **React.memo** prevents unnecessary re-renders of pure components
- **useCallback / useMemo** stabilize function and value identities to avoid render churn
- **FlatList** handles large lists efficiently by windowing only visible rows
- **Image caching** via `expo-image-manipulator` to resize before upload
- **Screen load tracking** reports first-paint timing to the backend

## Data Handling

- **React Query** caches API responses on the client with configurable staleness
- **Redis** caches frequently accessed data on the backend
- **Optimistic updates** for likes, ratings, and message reactions

## Background Processing

- **BullMQ queues** handle reminders, recommendations, and engagement-optimizer jobs so HTTP requests stay responsive
- **node-cron** schedules recurring jobs (every minute, hourly, daily)

## Custom Performance Monitoring

Rather than rely on a third-party SaaS, we built an in-house monitoring system:

- **Backend middleware** measures every request's total duration and status
- **`db.query` wrapper** measures every SQL query's duration and row count
- **Mobile-side hooks** measure screen load time and API call duration
- Data is streamed to the `PerformanceEvent` table and rendered in an **admin dashboard** with **p50, p95, and p99** percentiles
- **Error rate** and **slow request** thresholds trigger alerts

## Targets

| Metric | Target |
|--------|--------|
| API p95 latency | < 300 ms |
| DB query p95 | < 150 ms |
| Mobile screen load p95 | < 800 ms |
| Error rate | < 1% |
