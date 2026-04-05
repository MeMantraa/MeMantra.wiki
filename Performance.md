Our app is designed to be fast and responsive on all devices. We want users to open it, see content quickly, and interact without delays. 

**Frontend**

We must keep in mind that the frontend can be slow and experience delays if it continuously does unnecessary work. For example, if a screen re-renders every time something changes, the app can freeze for a moment. The solution to prevent this is to use React.memo, which prevents components from re-rendering when it is not needed. Hooks like useCallback and useMemo will ensure that functions and values are reused instead of recreated. For large lists of items, such as when the carousel gets longer, we can use FlatList. This ensures that only what is visible is rendered. Heavy animations or calculations will be handled by native modules, so the main JavaScript thread stays free.

**Handling of Data**

The handling of data is another part that we must think about when talking about performance. We need to focus on where data fetching can cause slowdowns. If there are places where the app needs to make several or similar requests at the same time, those requests must be optimized so they don’t waste time or network. A solution to this is to implement React Query on the client side (mobile folder) and Redis on the server side (backend folder). React Query will be used to cache the responses, and Redis will store the data that is frequently requested. This should ensure that the app will load information instantly without waiting for the backend every time.

**Background Task**

Notifications, remainders, etc should be running in the background. For that we will use BullMQ queues. By using that, the app and the server can stay responsive, and the background task will not block anything.

**Performance Tracking**

We also want to know exactly how fast the app loads and if any errors happen. For this, we built a custom performance monitoring system directly into MeMantra. The backend automatically tracks API response times, database query durations, and service operations through a middleware layer that records every request. On the mobile side, screen load times and API call durations are captured and sent to the backend as performance events. All of this data is accessible through an analytics page in the admin panel, which displays key metrics like p50, p95, and p99 response times, error rates, and slow request counts. This lets us identify bottlenecks, monitor error trends, and optimize the app without relying on any third-party tools.