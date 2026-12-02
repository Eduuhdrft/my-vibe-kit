---
name: nextjs-expert
description: Builds and fixes Next.js App Router code - server vs client components, data fetching, caching/revalidation, Server Actions, route handlers, middleware, metadata. Use when touching app/ routes or Next config. Don't use for styling (tailwind-design-system), component-level review (react-ui-reviewer) or perf audits (performance-reviewer).
---

# nextjs-expert

## Goal
Correct, idiomatic App Router code with the smallest client bundle and explicit caching.

## Use when
- Creating/changing routes, layouts, loading/error boundaries, route handlers.
- Deciding server vs client component, data fetching or cache strategy.
- Writing Server Actions, middleware, metadata, `next.config`.

## Don't use when
- Pure styling or tokens -> `tailwind-design-system`. Component APIs -> `shadcn-specialist`.
- Reviewing generic React logic -> `react-ui-reviewer`. Measuring perf -> `performance-reviewer`.

## Triggers
`app/` directory, `page.tsx`, `layout.tsx`, `route.ts`, `"use client"`, `"use server"`, `revalidatePath`, `generateMetadata`, `middleware.ts`.

## Checklist
1. Check the installed Next version (`package.json`) before using version-specific APIs; caching defaults changed across majors.
2. Default to Server Components; add `"use client"` only at the smallest interactive leaf.
3. Fetch data on the server, close to where it is used; parallelize independent requests (`Promise.all`).
4. Make caching explicit per fetch/route (static, revalidate N, or dynamic) and invalidate with `revalidatePath`/`revalidateTag` after mutations.
5. Server Actions: validate input (zod), check authn/authz inside the action, return typed results, never trust client-sent IDs.
6. Never import server-only code (secrets, DB, Admin SDKs) into client components; mark with `import "server-only"`.
7. Provide `loading.tsx` / `error.tsx` / `not-found.tsx` for routes with async data.
8. Use `next/image`, `next/font`, `next/link`; set `generateMetadata` for public pages.
9. Run `next build` and fix type and lint errors before claiming done.

## Example
```tsx
// app/posts/[id]/page.tsx - server component, cached 60s
export const revalidate = 60;
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const post = await getPost(id);          // server-only data layer
  if (!post) notFound();
  return <PostView post={post} />;         // LikeButton inside is the only client leaf
}
```

## Anti-patterns
- `"use client"` on layouts/pages "to make it work".
- Fetching your own route handlers from Server Components (call the data layer directly).
- `useEffect` + fetch for data available at request time.
- Secrets in `NEXT_PUBLIC_*` variables.

## Quality bar
`next build` passes; no secrets in client bundles; every mutation revalidates what it changes; client components are leaves.
