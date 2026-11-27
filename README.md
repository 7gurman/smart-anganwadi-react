# Smart Anganwadi Monitoring System (React + Vite)
Run: `npm install && npm run dev` · Build: `npm run build`

## Structure
- `src/App.jsx` — all screens (Worker: Home, Register, Growth, Children, Activities; Supervisor: Overview, Alerts, Reports) + child profile sheet
- `src/data.js` — seed data, alert rules, localStorage hook (`useDB`)
- `src/i18n.js` — Hindi / Punjabi labels
- `src/fx.js` — confetti; `src/index.css` — styles
- `public/` — manifest, service worker (production only), icon

## Rules
MUAC alerts (WHO, 6-59 months): <11.5 cm severe, <12.5 cm moderate. Center alerts: register missing, attendance <60%, present-but-not-fed, low stock.

## Next steps
Swap `useDB` for an API + DB, add login with roles, per-center scoping, offline sync queue.
