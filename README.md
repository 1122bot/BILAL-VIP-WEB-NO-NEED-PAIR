# Bilal VIP Bag — deployment layout

This repository is split for the guide's deployment model:

- `backend/`: Node.js bot/API for Pterodactyl or a VPS. Keep runtime database/session files and secrets on this server only.
- `frontend/`: static Login/Dashboard pages for Vercel. Update `frontend/vercel.json` with the backend's stable HTTPS domain before deploying.

## Pterodactyl

Upload the contents of `backend/` to the Pterodactyl server, create a private `.env` from `.env.example`, run `npm install`, and start with `npm start`. Keep the runtime `database/` files private on the server.

## Vercel

Import the repository and set Root Directory to `frontend`, Framework Preset to `Other`, and Build Command to empty. Replace `YOUR_BACKEND_DOMAIN` in `frontend/vercel.json` with the public HTTPS backend URL, then deploy.

Do not commit `.env`, bot tokens, Firebase credentials, WhatsApp sessions, or runtime database JSON files.
