# Brukerstøttesystem på gb-web01

**GrønnBank AS · Oppgave 3 · Oppdatert 2. desember 2026**

Nginx viser React på `http://192.168.10.2`. API-kall går til Express på `127.0.0.1:3000`. Sakene lagres i SQLite på serveren.

## Hent koden og publiser React

Kjør dette på `gb-web01` som `lokaladmin`. Kommandoene henter siste commit, bygger React og kopierer bygget til webmappen. Kopieringen skjer bare hvis bygget lykkes.

```bash
cd ~/gronnbank-support-kode
git pull --ff-only origin main
git log -1 --oneline
npm ci --include=dev && npm run build && sudo cp -r dist/. /var/www/gronnbank-support/
```

Ved første installasjon klones repoet til `~/gronnbank-support-kode`, og webmappen opprettes med `sudo mkdir -p /var/www/gronnbank-support`. Se [[Oppgave 3 - Oppsett fra start]] for førstegangsoppsettet.

## Nginx-konfigurasjonen

Filen ligger i `/etc/nginx/sites-available/gronnbank-support`. Nginx viser React-filene fra `/var/www/gronnbank-support` og sender `/api/` videre til Express. Nginx setter `X-Client-IP` til klientens IP-adresse.

```nginx
server {
    listen 80;
    server_name 192.168.10.2;
    root /var/www/gronnbank-support;
    index index.html;

    location /api/ {
        proxy_set_header X-Client-IP $remote_addr;
        proxy_pass http://127.0.0.1:3000;
    }
}
```

Filen aktiveres med en symbolsk lenke i `/etc/nginx/sites-enabled/`. Etter endringer i Nginx-filen bruker du:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## Express-tjenesten

Filen ligger i `/etc/systemd/system/gronnbank-support.service`. Express kjører som tjenestebrukeren `gronnbank-support` og starter når serveren starter. `DATABASE_PATH` angir databasefilen, og `SUPPORT_CLIENT_SUBNET` angir hvilket nett som har supporttilgang.

```ini
[Unit]
Description=GronnBank brukerstotte

[Service]
User=gronnbank-support
WorkingDirectory=/opt/gronnbank-support/backend
Environment=DATABASE_PATH=/var/lib/gronnbank-support/saker.sqlite
Environment=SUPPORT_CLIENT_SUBNET=192.168.10.0/28
ExecStart=/usr/bin/node server.cjs
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Kjør `sudo systemctl daemon-reload` etter endring i tjenestefilen. Bruk `sudo systemctl enable --now gronnbank-support` ved første oppstart og `sudo systemctl restart gronnbank-support` etter en backend oppdatering.

## Express-koden

Koden ligger i `backend/server.cjs` i Git-repoet. Dette viser hvilken databasefil Express åpner, og ruten som brukes for å sjekke at API-et svarer.

```javascript
const databasefil = process.env.DATABASE_PATH || join(__dirname, 'data', 'saker.sqlite');
mkdirSync(dirname(databasefil), { recursive: true });
const db = new DatabaseSync(databasefil);

// Fra rutene i server.cjs.
app.get('/api/helse', (_req, res) => {
  res.json({ status: 'ok' });
});
```

Behold `/var/lib/gronnbank-support/saker.sqlite` når du oppdaterer systemet. `gb-klient01` kan sende inn en sak og få et saksnummer. På `gb-admin01` kan support se, endre og avslutte saker. Labben bruker HTTP og tilgang basert på IP-nett. Bruk oppdiktede saker.

## Test og feilsøking

```bash
systemctl is-active gronnbank-support
curl -i http://127.0.0.1:3000/api/helse
curl -i http://192.168.10.2/api/helse
```

Tjenesten skal vise `active`, og begge API testene skal gi **HTTP 200** og `{"status":"ok"}`. API-et svarer både direkte og via Nginx, og Express starter automatisk.
