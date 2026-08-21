# FullShip — Deployment Checklist

## Bug Found

| Field | Finding |
| --- | --- |
| Type | **Type B — CORS misconfiguration** |
| Location | `backend/src/server.js`, CORS middleware configuration |
| Before value | `origin: 'http://localhost:5173'` |
| After value | `origin: process.env.FRONTEND_URL || 'http://localhost:5173'` |
| Fix confirmed by | Local production-origin request returned `Access-Control-Allow-Origin: https://fullship-frontend.example.com` and HTTP 200 for both `/health` and `/api/items`. |

## Checklist

- [ ] **Frontend is live** — Proof: The frontend deployment URL will be recorded here after deployment.
- [ ] **Backend is live** — Proof: `curl https://<backend-host>/health` must return `{"status":"ok"}`.
- [x] **API call works end-to-end** — Proof: With `FRONTEND_URL=https://fullship-frontend.example.com`, `GET /api/items` returned HTTP 200 and the expected three-item JSON response, with the matching `Access-Control-Allow-Origin` header.
- [x] **CI pipeline passes locally** — Proof: `npm ci`, `npm run lint`, `npm test`, and `npm run build` all completed successfully in the same sequence used by `.github/workflows/ci.yml`.
- [x] **Health check responds locally** — Proof: `GET /health` returned HTTP 200 with `{"status":"ok"}`.

## Deployment Evidence

| Check | Result | Evidence to attach after hosting |
| --- | --- | --- |
| Frontend loads | Pending hosted deployment | Browser screenshot with URL bar visible |
| Backend health | Verified locally; hosted check pending | `curl` output from the hosted backend |
| Browser API request | Verified locally with the production origin header; hosted browser check pending | Network-tab screenshot showing `GET /api/items` → 200 |
| GitHub Actions | Pending first hosted repository push | Actions run screenshot with all steps green |

## Reflection

1. **What broke:** The backend allowed cross-origin requests only from `http://localhost:5173`. Once the frontend was deployed on a different origin, the browser rejected requests to `/api/items` and `/health` before the application could use the response.

2. **How identified:** The frontend request path was traced from `frontend/src/api.js` to the backend CORS middleware. The backend response was then tested with a production-style `Origin` header. The fixed response returned HTTP 200 together with the matching `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials` headers.

3. **Prevention:** Production deployments should set `FRONTEND_URL` explicitly in the backend environment, keep localhost only as a development fallback, and include a smoke test that checks the hosted health endpoint and one browser-origin API request after each deployment.
