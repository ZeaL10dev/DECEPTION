# DECEPTION — Multiplayer Web App (MVP)

Project terdiri dari `client/` (React + Vite) dan `server/` (Express + Socket.IO).

## Deploy backend ke Render
1. Push seluruh isi repository ini ke GitHub.
2. Di Render pilih **New → Blueprint** lalu pilih repository DECEPTION.
3. Render membaca `render.yaml`; buat service `deception-server`.
4. Setelah deploy, salin URL service Render (contoh format: `https://deception-server.onrender.com`).
5. Pada Environment service Render, isi `CLIENT_ORIGIN` dengan URL frontend Vercel. Untuk sementara, isi URL Vercel setelah frontend dibuat. Jika ada lebih dari satu origin, pisahkan dengan koma.

Health check backend: `/health`. Socket.IO endpoint berada pada origin backend yang sama.

## Deploy frontend ke Vercel
1. Import repository GitHub yang sama di Vercel.
2. Set **Root Directory** ke `client`.
3. Framework: Vite; Build Command: `npm run build`; Output Directory: `dist`.
4. Tambahkan Environment Variable `VITE_SERVER_URL` dengan URL backend Render (tanpa path `/health`).
5. Deploy.
6. Kembali ke Render dan set `CLIENT_ORIGIN` menjadi URL production Vercel, lalu redeploy backend.

## Local development
Server: `cd server && npm install && npm run dev` (port 3001).
Client: `cd client && npm install && npm run dev` (port 5173).

## MVP limitations
Ini masih prototype. Game memerlukan tepat 7 pemain; data kartu dan beberapa aturan masih demo/sederhana. Untuk produksi dibutuhkan penyimpanan persisten, identitas pemain stabil, pemulihan koneksi, rate limiting, timer server, dan validasi input tambahan.
