---
name: react-router
description: Route, navigation, authentication guard, and permission metadata patterns for this Vite HashRouter SPA. Use when adding or changing routes, navigation, URL state, or route access control.
license: Apache-2.0
metadata:
  author: m2
  version: '3.0'
---

# React Router in this project

The application uses react-router-dom 7 with HashRouter, not a Data Router or an RSC/Next.js router. Routes are rendered through useRoutes in src/router/index.tsx. Preserve that architecture unless a separately approved router migration is in scope.

## Route declaration and rendering

- Declare feature routes in src/router/dynamicRoutes.tsx with lazy Component loading and the existing meta fields.
- Route metadata has product consequences: meta.requiresAuth determines whether AuthGuard is applied; meta.name is the permission/menu identifier; meta.title is route presentation metadata. Add or change them deliberately.
- src/router/index.tsx owns route composition: it wraps lazy views with Suspense, applies guards, posts iframe route notifications, and switches the html.route-responsive-rem class from meta.remMode. Do not repeat those concerns in page components.
- Normal page navigation uses Link or NavLink. Use useNavigate for a workflow redirect after a user action. Use useParams and useSearchParams for URL state.
- Keep meaningful filter, tab, and detail state in the URL when it needs to survive refresh/share. Validate and normalize query values before using them.

Do not introduce window.location for in-app navigation, useRouter, Next.js routing APIs, createBrowserRouter, RouterProvider, loaders, actions, or useFetcher. A future Data Router proposal must explicitly evaluate createHashRouter and the deployment impact before replacing HashRouter.

## Access control and route guards

The existing access path is:

1. AuthGuard and pageGuard perform the client-side route decision.
2. pageGuard validates supported SSO query parameters through checkAndUpdateJQToken, retains business query parameters, and removes consumed auth parameters.
3. authStore.hasAuthenticated(meta.name) normally decides whether a protected route is permitted. menusConfig controls menu visibility and the default entry selected for root or intvMng.
4. notPermissionRedirectIndex handles the existing denied-route redirect behavior.

For a new protected route, set the existing metadata and permission source. Change menusConfig only when the route must appear in a menu or affect the default entry. Do not add scattered permission checks to each view, duplicate token parsing, or invent a second redirect policy.

Client-side guards control navigation and user experience only. API and backend authorization remain the security boundary; never treat a hidden route or disabled action as authorization.

## URL and lifecycle boundaries

- Preserve query parameters unrelated to the guard when cleaning an SSO URL.
- Avoid effects that merely mirror route data into component state. Use effects for external synchronization such as the existing iframe notification, with complete dependencies and cleanup where needed.
- Route-level responsive-rem behavior belongs in route metadata. Do not toggle global typography classes inside feature pages.
- Keep route components focused on feature UI and use existing API/hook/store boundaries for data, loading, errors, and cancellation.

## Verification

When route access changes, cover the allowed and denied paths, auth-query cleanup, and redirects without exposing protected page content. Existing references are test/router/pageGuard.test.ts and test/router/dynamicRoutes.test.tsx. For navigation UI, test a MemoryRouter scenario rather than the entire application shell.
