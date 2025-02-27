# Route Configuration

## Overview

HoneyTrip uses React Router 7's route configuration system. Routes are defined in `app/routes.ts` using the declarative API provided by React Router 7.

## Route Definition

```typescript
// app/routes.ts
import {
  type RouteConfig,
  route,
  index,
  layout,
} from "@react-router/dev/routes";

export const routes: RouteConfig = [
  index("./home.tsx"),
  route("about", "./about.tsx"),

  layout("./auth/layout.tsx", [
    route("login", "./auth/login.tsx"),
    route("register", "./auth/register.tsx"),
  ]),

  route("trips", [
    index("./trips/home.tsx"),
    route(":tripId", "./trips/trip.tsx"),
    route("new", "./trips/new.tsx"),
  ]),

  route("recipes", [
    index("./recipes/home.tsx"),
    route(":recipeId", "./recipes/recipe.tsx"),
    route("new", "./recipes/new.tsx"),
  ]),
];
```

````

## Type Safety

HoneyTrip leverages React Router 7's type generation for route modules. This provides typed:

- URL params
- Loader data
- Action data
- Component props

These types can be imported from `./+types/<route-filename>` in each route module.

## Prefetching

The application uses React Router 7's prefetching capabilities to improve performance:

```tsx
<Link to={href("/trips/:tripId", { tripId: "123" })} prefetch="intent" />
```

## Offline Data Handling

For offline-first functionality, we use a combination of:

- React Router's data APIs for online operation
- Custom sync queue for offline changes
- Local storage for caching route data

````

### 3. Update API Documentation

Your `ApiEndpoints.md` file should be updated to reflect how React Router 7 handles data loading and mutations:

````markdown
## Data Loading

React Router 7 uses the loader and action functions for data loading and mutations.

### Loaders

```typescript
// Trip loader example
export async function loader({ params }: LoaderFunctionArgs) {
  const { tripId } = params;
  return getTrip(tripId);
}

// Usage with type safety
import { useLoaderData } from "react-router";
import { loader } from "./+types/trips.trip";

export default function Trip() {
  const trip = useLoaderData<typeof loader>();
  // trip is fully typed
}
```
````

### Actions

```typescript
// Trip action example
export async function action({ request, params }: ActionFunctionArgs) {
  const { tripId } = params;
  const formData = await request.formData();
  const name = formData.get("name");

  return updateTrip(tripId, { name });
}

// Usage with type safety
import { useActionData, Form } from "react-router";
import { action } from "./+types/trips.trip";

export default function TripEdit() {
  const actionData = useActionData<typeof action>();

  return (
    <Form method="post">
      <input name="name" />
      <button type="submit">Save</button>
    </Form>
  );
}
```

### 4. Update Entry Point References

Make sure any references to entry points are updated to match React Router 7 conventions:

## Entry Points

HoneyTrip uses the standard React Router 7 entry points:

- `entry.server.tsx` - For server-side rendering
- `entry.client.tsx` - For client-side hydration

### Server Entry

```tsx
// entry.server.tsx
import { ServerRouter, EntryContext, handleDataRequest } from "react-router";
import { renderToString } from "react-dom/server";
import { routes } from "./routes";

export default async function handleRequest(
  request: Request,
  responseStatusCode: number,
  responseHeaders: Headers,
  context: EntryContext,
) {
  // Handle data requests (.data suffix for API endpoints)
  const isDataReq = new URL(request.url).pathname.endsWith(".data");
  if (isDataReq) {
    return handleDataRequest(request, { routes });
  }

  const html = renderToString(
    <ServerRouter
      context={context}
      routes={routes}
      url={request.url}
      defaultErrorBoundary={true}
    />,
  );

  return new Response(`<!DOCTYPE html>${html}`, {
    status: responseStatusCode,
    headers: {
      ...Object.fromEntries(responseHeaders),
      "Content-Type": "text/html",
    },
  });
}
```

### Client Entry

```tsx
// entry.client.tsx
import { HydratedRouter } from "react-router/dom";
import { routes } from "./routes";
import { hydrateRoot } from "react-dom/client";

hydrateRoot(document, <HydratedRouter routes={routes} hydrate={true} />);
```

`````

### 5. Update Package.json References

Make sure to add a note about required dependencies:

````markdown
## Dependencies

HoneyTrip requires the following dependencies for React Router 7:

```json
{
  "dependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "react-router": "^7.0.0",
    "@react-router/dev": "^7.0.0",
    "@react-router/cloudflare": "^7.0.0"
  }
}
```
`````

> Note: React Router 7 requires Node.js 20+ and React 18+

### 6. Update Type-Safe Link References

Add information about the new `href` utility for type-safe links:

## Type-Safe Links

HoneyTrip uses React Router 7's new type-safe `href` utility:

```tsx
import { href } from "react-router";

// Type-safe URL building
const tripLink = href("/trips/:tripId", { tripId: "123" });

// In components
<Link to={href("/trips/:tripId", { tripId: trip.id })}>
  View Trip: {trip.name}
</Link>;
```

This provides compile-time checking of route paths and parameters.
