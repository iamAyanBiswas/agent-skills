# Authentication — Next.js Frontend (Better Auth)

Check better-auth package is already installed or not, if not then install it.

## Installation

```bash
npm install better-auth
```

## proxy (prev Middleware) setup 

```typescript
// src/proxy.ts (Next.js 16+)
import { NextRequest, NextResponse } from "next/server";
import { getSessionCookie } from "better-auth/cookies";

export async function proxy(request: NextRequest) {
	const sessionCookie = getSessionCookie(request);

	// Optimistic redirect (not secure, just for UX)
	if (!sessionCookie) {
		return NextResponse.redirect(new URL("/sign-in", request.url));
	}

	return NextResponse.next();
}

export const config = {
	matcher: ["/dashboard/:path*", "/admin/:path*"],
};
```

## Client setup — `src/lib/auth-client.ts`

```typescript
import { createAuthClient } from 'better-auth/react';
import { env } from '@/lib/env';

export const authClient = createAuthClient({
  baseURL: env.NEXT_PUBLIC_APP_URL,
  basePath: '/api/auth',
  ...//others config (if needed)
});
```


## Getting the session in Client Components

```typescript
"use client";

import { authClient } from "@/lib/auth-client";
import { useRouter } from "next/navigation";
import { useEffect } from "react";

export function Dashboard() {
	const { data: session, isPending } = authClient.useSession();
	const router = useRouter();

	useEffect(() => {
		if (!isPending && !session) router.push("/sign-in");
	}, [session, isPending, router]);

	if (isPending) return <div>Loading...</div>;

	return (
    <div>
		  <h1>Welcome {session.user.name}</h1>
      <button onClick={() => authClient.signOut()}>Sign Out</button>
    </div>
	);
}
```

## Getting the session in Server Components 
```typescript
import { authClient } from "@/lib/auth-client";
import { headers } from "next/headers";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
	const { data: session } = await authClient.getSession({
		fetchOptions: {
			headers: {
				cookie: (await headers()).get("cookie") || "",
			},
		},
	});

	if (!session) redirect("/sign-in");

	return <h1>Welcome {session.user.name}</h1>;
}
```
