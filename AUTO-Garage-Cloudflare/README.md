# AUTO Garage – Cloudflare Workers + D1

Această versiune este pregătită pentru Cloudflare Workers și D1. Nu folosește Express, SQLite local sau Node.js în runtime.

## Fișiere
- `src/worker.js` – API și autentificare
- `public/` – interfața web
- `schema.sql` – tabelele bazei de date
- `wrangler.jsonc` – configurarea Worker-ului

## Publicare (pe scurt)
1. Creează o bază D1 numită `auto-garage-db` în Cloudflare.
2. Copiază ID-ul bazei în `wrangler.jsonc`, în loc de `PASTE_DATABASE_ID_HERE`.
3. În terminal, în folderul proiectului rulează `npm install`.
4. Creează tabelele: `npx wrangler d1 execute auto-garage-db --remote --file=./schema.sql`.
5. Configurează secretele:
   - `npx wrangler secret put SESSION_SECRET` (introdu o valoare lungă, aleatoare)
   - `npx wrangler secret put SETUP_KEY` (introdu o cheie aleasă de tine)
6. Publică: `npm run deploy`.
7. Deschide adresa Worker-ului și creează primul cont Fondator din formularul „Configurare inițială”, folosind cheia SETUP_KEY.

## Important
- Nu publica și nu trimite nimănui `SESSION_SECRET` sau `SETUP_KEY`.
- Alege o parolă Fondator de minimum 10 caractere.
- Păstrează copii de siguranță ale bazei D1.
- Facturile din acest panou sunt evidențe interne; nu reprezintă automat facturi fiscale conforme cu legislația RO/e-Factura.
