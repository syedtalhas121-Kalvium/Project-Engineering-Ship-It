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

- [x] **Frontend is live for verification** — Proof: Temporary public preview at https://4173-idw1enr4ssf1zgs3eke8u-1d99d568.sg1.manus.computer/ rendered the FullShip Dashboard and all three items in a browser. This is not a Vercel deployment.
- [x] **Backend is live for verification** — Proof: Temporary public backend at https://4310-idw1enr4ssf1zgs3eke8u-1d99d568.sg1.manus.computer responded successfully. This is not a Render deployment.
- [x] **API call works end-to-end** — Proof: The public frontend was built with `VITE_API_URL` set to the public backend URL; the browser rendered Ship Engine, Navigation Setup, and Hull Plating. Direct public requests to `/api/items` returned HTTP 200 with the matching `Access-Control-Allow-Origin` header.
- [x] **CI pipeline passes** — Proof: GitHub Actions completed successfully on `main`: https://github.com/syedtalhas121-Kalvium/Project-Engineering-Ship-It/actions/runs/32469254873
- [x] **Health check responds** — Proof: `curl https://4310-idw1enr4ssf1zgs3eke8u-1d99d568.sg1.manus.computer/health` returned HTTP 200 with `{"status":"ok"}`.

## Deployment Evidence

| Check | Result | Evidence |
| --- | --- | --- |
| Frontend loads | Verified on a temporary public preview | https://4173-idw1enr4ssf1zgs3eke8u-1d99d568.sg1.manus.computer/ |
| Backend health | Verified on a temporary public backend | https://4310-idw1enr4ssf1zgs3eke8u-1d99d568.sg1.manus.computer/health |
| Browser API request | Verified; browser rendered the three API-provided items | Public frontend preview and matching backend CORS response |
| GitHub Actions | Passed | https://github.com/syedtalhas121-Kalvium/Project-Engineering-Ship-It/actions/runs/32469254873 |

## Hosting Limitation

Render and Vercel deployment was intentionally skipped because no authenticated deployment accounts were available in the execution environment. The two public URLs above are temporary sandbox-hosted verification endpoints and must not be presented as Render or Vercel URLs. To satisfy the original hosting requirement fully, deploy `backend` to Render, set `FRONTEND_URL` to the final frontend origin, deploy `frontend` to Vercel or Netlify with `VITE_API_URL` set to the backend URL, and replace the temporary proofs above.

## Reflection

1. **What broke:** The backend allowed cross-origin requests only from `http://localhost:5173`. Once the frontend was deployed on a different origin, the browser rejected requests to `/api/items` and `/health` before the application could use the response.

2. **How identified:** The frontend request path was traced from `frontend/src/api.js` to the backend CORS middleware. The backend response was then tested with a production-style `Origin` header. The fixed response returned HTTP 200 together with the matching `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials` headers.

3. **Prevention:** Production deployments should set `FRONTEND_URL` explicitly in the backend environment, keep localhost only as a development fallback, and include a smoke test that checks the hosted health endpoint and one browser-origin API request after each deployment.
