# Jurnal tensiune și glicemie (aplicație separată)

Aplicație web instalabilă (PWA). Merge fără internet, nu are server propriu și nu are legătură cu niciun cont Claude.

## Unde stau datele
- **Pe telefon**, în memoria browserului (Chrome). Asta e copia principală.
- **În Google Drive-ul persoanei** (opțional): un fișier într-un dosar ascuns („appDataFolder”) pe care îl vede doar această aplicație. Permisiunea cerută e `drive.appdata`, pe care Google o clasifică „non-sensitive”: aplicația NU vede restul fișierelor din Drive.
- **Fișier de rezervă** (buton „Trimite copia” / „Descarcă copia”), care se poate încărca înapoi.

## Fișiere
- `index.html` – aplicația
- `config.js` – aici se pune ID-ul de client Google (singura configurare)
- `sw.js` – face aplicația să meargă fără internet
- `manifest.webmanifest`, `icon-*.png` – iconița și numele aplicației

## Pași de configurare (o singură dată)

### A. GitHub Pages
1. Pe github.com creezi un depozit **public** gol (ex. `jurnal-tensiune`). Pe planul gratuit, GitHub Pages merge doar cu depozite publice. Depozitul conține doar codul, nu date medicale.
2. Încarci aceste fișiere în rădăcina depozitului.
3. Settings → Pages → Source: „Deploy from a branch”, branch `main`, folder `/ (root)`.
4. Adresa aplicației devine `https://NUMELE-TAU.github.io/jurnal-tensiune/`.

### B. Google Drive (ID de client OAuth)
1. https://console.cloud.google.com → creezi un proiect nou (ex. „Jurnal tensiune”).
2. APIs & Services → Library → „Google Drive API” → Enable.
3. Menu → Google Auth platform → Branding → Get Started:
   - App name: „Jurnal tensiune și glicemie”, User support email: emailul tău.
   - Audience: **External**.
   - Contact information: emailul tău. Accepți politica și Create.
   - Nu încărca logo (un logo cere verificare de brand de la Google).
4. Google Auth platform → Data Access → Add or remove scopes → bifezi `.../auth/drive.appdata` → Update → Save.
5. Google Auth platform → Clients → Create Client → Application type: **Web application** → Authorized JavaScript origins: `https://NUMELE-TAU.github.io` (fără `/jurnal-tensiune` și fără bară la final) → Create. Copiezi „Client ID”.
6. Google Auth platform → Audience → **Publish app** (trece din „Testing” în „In production”). În „Testing” doar 100 de utilizatori adăugați manual pot intra și apare ecranul „aplicație neverificată”.
7. Pui Client ID în `config.js`: `googleClientId: '....apps.googleusercontent.com'`.

## Instalarea pe telefonul persoanei (Android, Chrome)
1. Deschide linkul în Chrome.
2. Apasă „Instalează aplicația” din pagină (sau meniul ⋮ → „Adaugă pe ecranul de pornire” / „Instalează aplicația”).
3. Deschide aplicația de pe iconiță → „Conectează Google Drive” → alege contul → „Permite”.

## Limite cunoscute (spuse direct)
- Google dă aplicațiilor fără server un acces valabil cam o oră. După aceea, salvarea în Drive mai cere o atingere pe butonul „Salvează în Google Drive” (apare singur când e nevoie). Valorile sunt oricum salvate pe telefon între timp.
- Dacă se șterg datele Chrome („Șterge datele site-ului”) sau se dezinstalează aplicația, copia de pe telefon dispare. Ce a ajuns în Drive rămâne.
- Sincronizarea cu Drive a fost testată cu un Google simulat, nu cu contul real. Trebuie verificată o dată pe telefon după configurare.
