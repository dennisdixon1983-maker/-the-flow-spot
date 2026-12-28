# The Flow Spot

React and Vite application deployed on Vercel.

## Local development

1. Copy `.env.example` to `.env.local`.
2. Fill in the Firebase web app configuration values.
3. Set `GEMINI_API_KEY` to a server-side Google AI Studio key. Do not prefix it with `VITE_`; Vite variables are exposed to browsers.
4. In Firebase Console, enable Anonymous Authentication and create the Firestore database.
5. Run:

   ```bash
   npm install
   npm run dev
   ```

The Gemini endpoint is a Vercel serverless function under `/api`. It is not available through Vite's development server; use a Vercel preview deployment to test AI features locally, or configure a local function emulator.

## Vercel deployment

Import this repository into Vercel and add these environment variables for the Preview and Production environments:

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `GEMINI_API_KEY` (server-side only; never use a `VITE_` prefix)

Redeploy after changing environment variables. Configure and test Firestore security rules in Firebase Console before accepting public threat reports.

The AI endpoint has a small per-instance request limit; configure Vercel-level rate limiting as well before promoting it for broad public use.

## Checks

```bash
npm run lint
npm run build
```
