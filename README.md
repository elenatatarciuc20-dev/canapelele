# Canapele Craiova

Site Angular (standalone components, Angular 18) pentru vânzarea de canapele — catalog cu filtre responsive, pagină de detaliu produs, formular de contact și panou de administrare cu CRUD complet pentru produse.

## Rulare locală

Necesită Node.js 18+ și npm instalate (nu erau disponibile în mediul în care a fost generat codul).

```bash
npm install
npm start        # ng serve, pe http://localhost:4200
```

## Build de producție

```bash
npm run build
```

Rezultatul apare în `dist/canapele-craiova/browser`, gata de urcat pe hosting. `robots.txt` și `sitemap.xml` sunt copiate automat la rădăcina build-ului (vezi `angular.json` → `assets`).

## Admin

- Rută: `/admin/login`
- Utilizator demo: `admin`
- Parolă demo: `craiova2026`

Autentificarea este una simplă, fără server (verificare locală + `sessionStorage`), utilă pentru demo. **Pentru producție reală**, credențialele trebuie mutate pe un backend cu autentificare securizată (ex: JWT + hashing parole), nu ținute în codul frontend.

Datele produselor sunt salvate în `localStorage` (cheie `canapele-craiova.sofas`), pre-populate cu 12 produse demo la prima rulare. CRUD-ul (adăugare, editare, ștergere) funcționează integral din panoul admin, dar e local browserului — pentru mai mulți utilizatori/persistență reală e nevoie de un API + bază de date.

## Imagini

Produsele demo folosesc imagini placeholder de la `picsum.photos` (deterministe, pe seed). Înlocuiește câmpul `imagine` / `imaginiGalerie` din formularul admin cu URL-uri reale ale canapelelor tale.

## Structură

```
src/app/
  core/           # modele, servicii (SofaService cu CRUD, AuthService), guard admin
  shared/         # navbar, footer
  features/
    home/         # pagina principală
    catalog/      # listă produse + filtre + card produs
    sofa-detail/  # pagina de detaliu produs
    contact/      # formular contact + hartă
    admin/        # login, dashboard CRUD, formular produs
```
