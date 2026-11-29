# ModForge

ModForge is a vehicle modification tracker. It gives car and motorcycle enthusiasts one place to plan a build, track its parts and budget, and share it with other signed-in users when they're ready.

[Open the live app](https://modforgefs.netlify.app/) · [Browse the source](https://github.com/mattnorthcutt/ModForgeFS)

## Try it

The live app opens on the sign-in screen. Register or sign in to try this workflow:

1. Create a build with a vehicle name, goal, status, and budget.
2. Open the build and add a modification part with its cost. Assign a tag to organize the part.
3. Change the build's visibility to public and look for it on the Community page. Switch it back to private when you're done.

## How it works

- **Frontend:** React and Vite render build, part, tag, and account screens. Client-side API managers handle requests to the backend.
- **Backend:** C# and ASP.NET Core controllers handle authentication, builds, parts, and tags. ASP.NET Core Identity stores accounts, and the API uses a session cookie.
- **Database:** EF Core maps builds to owner profiles, parts to builds, and the many-to-many relationship between parts and tags through `ModTag`. PostgreSQL stores the data.
- **Deployment:** Netlify hosts the frontend, Render hosts the API, and Neon hosts PostgreSQL. The API uses a configured frontend origin for credentialed requests.

### A technical decision: build visibility

I enforce build visibility on the API. The build details endpoint lets an owner view their own build and lets another signed-in user view it when it is public. The Community endpoint returns public builds, and build updates are scoped to the signed-in owner's profile. This keeps the access rule consistent across the build details page and direct API requests.

## Run locally

You'll need the .NET 9 SDK, the EF Core 8 CLI (`dotnet ef`), Node.js with npm, and a local PostgreSQL database.

From the repository root, configure the API with development-only values:

```bash
dotnet user-secrets set ModForgeDbConnectionString 'Host=localhost;Port=5432;Database=modforge;Username=YOUR_LOCAL_USER;Password=YOUR_LOCAL_PASSWORD'
dotnet user-secrets set AdminPassword 'YOUR_LOCAL_SEED_PASSWORD'
dotnet user-secrets set FrontendUrl 'http://localhost:5173'
dotnet ef database update
dotnet run --launch-profile http
```

The API listens at `http://localhost:5000`. Use `/health` to check that it's running and `/swagger` to explore the endpoints in development. Create `client/.env.local` with this setting so the Vite dev server proxies relative API requests to the local backend:

```dotenv
VITE_API_BASE_URL=
```

In another terminal, start the frontend:

```bash
cd client
npm ci
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`. Use `localhost` consistently when testing cookies.
