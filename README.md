
# BOS MOTORS — Site (RO/RU, gratis)

Acesta este un șablon simplu, **fără server**, pe care îl poți pune **gratis** pe GitHub Pages.
Include:
- Paginile: `index.html`, `products.html`, `about.html`, `contact.html`
- Bilingv (Română / Rusă)
- Listă de produse din `data/products.json` (cu stoc)
- Contact prin `mailto:` și WhatsApp (gratuit, fără backend)

## Cum rulezi local
1. Descarcă arhiva (zip) și dezarhivează.
2. Deschide folderul în VS Code (File → Open Folder).
3. Dublu click pe `index.html` (sau instalează extensia VS Code **Live Server** pentru refresh rapid).

## Cum publici gratis (GitHub Pages)
1. Fă cont pe https://github.com (gratuit).
2. Creează un repo nou, de ex. `bosmotors-site`.
3. În pagina repo-ului → **Add file** → **Upload files** → urcă toate fișierele din acest folder.
4. Mergi la **Settings** → **Pages** → **Source: Deploy from a branch**.
5. Selectează **Branch: main**, **/ (root)** → **Save**.
6. Așteaptă 1-2 minute, vei primi un link de forma `https://<user>.github.io/bosmotors-site/`.

## Personalizare rapidă
- Logo: `assets/img/logo.png` (deja setat cu logo-ul primit).
- Culori: `assets/css/style.css` (schimbă `--brand` dacă vrei alt roșu).
- Date contact: în `about.html` (ID Fiscal, adresă, telefon, email) și în footer.
- Produse: `data/products.json` (poți adăuga câmpuri noi).
- Hartă: în `contact.html` schimbă `src` la `<iframe>` cu locația ta.

Succes!
