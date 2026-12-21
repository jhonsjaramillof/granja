# App de granja instalable (PWA) — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Convertir el prototipo `docs/prototipo-v1.html` en una PWA instalable, offline y compatible con Android e iPhone, publicada en GitHub Pages.

**Architecture:** Sitio estático sin build. `index.html` autocontenido (HTML+CSS+JS), más `manifest.webmanifest`, `sw.js` (precache + stale-while-revalidate), íconos PNG generados desde SVG y `README.md`. Sin dependencias, sin servidor, datos solo en `localStorage`.

**Tech Stack:** HTML, CSS, JavaScript vanilla, Service Worker API, Web App Manifest, `rsvg-convert`, `git`, `gh` CLI.

## Global Constraints

- Sin build, sin `npm`, sin dependencias externas.
- Sin nube, sin cuentas, sin sincronización. Datos solo en `localStorage['granja-v1']`.
- La lógica y las vistas del prototipo (Inicio, Animales, Gallinas, Dinero, Horarios, Guía) no cambian de comportamiento.
- El formato del respaldo no cambia: JSON del objeto de estado.
- Repo público `granja` en la cuenta `jhonsjaramillof`, rama `main`, GitHub Pages desde la raíz.
- URL final: `https://jhonsjaramillof.github.io/granja/`
- Cada despliegue debe subir la versión de `CACHE` en `sw.js`.

---

### Task 1: Íconos

**Files:**
- Create: `icons/icon.svg`
- Create: `icons/icon-maskable.svg`
- Create: `icons/icon-192.png`
- Create: `icons/icon-512.png`
- Create: `icons/icon-maskable-512.png`
- Create: `icons/apple-touch-icon-180.png`

**Interfaces:**
- Produces: rutas de íconos que consumen `manifest.webmanifest` y `index.html`.

- [ ] **Step 1: Crear `icons/icon.svg`**

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
  <rect width="512" height="512" fill="#2E5A32"/>
  <path d="M256 118 C318 118 366 196 366 272 C366 344 318 396 256 396 C194 396 146 344 146 272 C146 196 194 118 256 118 Z" fill="#F0D98A"/>
  <ellipse cx="222" cy="240" rx="24" ry="36" fill="#FFFFFF" opacity=".28" transform="rotate(-18 222 240)"/>
</svg>
```

- [ ] **Step 2: Crear `icons/icon-maskable.svg`**

Igual que `icon.svg` pero con el huevo escalado al 85% alrededor del centro (zona segura de 80%):

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
  <rect width="512" height="512" fill="#2E5A32"/>
  <g transform="translate(256 256) scale(.85) translate(-256 -256)">
    <path d="M256 118 C318 118 366 196 366 272 C366 344 318 396 256 396 C194 396 146 344 146 272 C146 196 194 118 256 118 Z" fill="#F0D98A"/>
    <ellipse cx="222" cy="240" rx="24" ry="36" fill="#FFFFFF" opacity=".28" transform="rotate(-18 222 240)"/>
  </g>
</svg>
```

- [ ] **Step 3: Generar los PNG**

Run:
```bash
rsvg-convert -w 192 -h 192 icons/icon.svg -o icons/icon-192.png
rsvg-convert -w 512 -h 512 icons/icon.svg -o icons/icon-512.png
rsvg-convert -w 512 -h 512 icons/icon-maskable.svg -o icons/icon-maskable-512.png
rsvg-convert -w 180 -h 180 icons/icon.svg -o icons/apple-touch-icon-180.png
```

- [ ] **Step 4: Verificar tamaños**

Run: `identify -format '%f %wx%h\n' icons/*.png`
Expected: `icon-192.png 192x192`, `icon-512.png 512x512`, `icon-maskable-512.png 512x512`, `apple-touch-icon-180.png 180x180`.

- [ ] **Step 5: Commit**

```bash
git add icons && git commit -m "feat: íconos de la app"
```

---

### Task 2: Manifest

**Files:**
- Create: `manifest.webmanifest`

**Interfaces:**
- Consumes: íconos de Task 1.
- Produces: `manifest.webmanifest` enlazado desde `index.html` en Task 4.

- [ ] **Step 1: Crear `manifest.webmanifest`**

```json
{
  "name": "Mi granja",
  "short_name": "Mi granja",
  "description": "Administración de la granja familiar: animales, gallinas, dinero, horarios y guía.",
  "lang": "es",
  "dir": "ltr",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "background_color": "#EEF2E8",
  "theme_color": "#2E5A32",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "icons/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

- [ ] **Step 2: Validar JSON**

Run: `python3 -c "import json;d=json.load(open('manifest.webmanifest'));assert d['display']=='standalone';assert d['start_url']=='./';print('ok')"`
Expected: `ok`

- [ ] **Step 3: Commit**

```bash
git add manifest.webmanifest && git commit -m "feat: manifest de la PWA"
```

---

### Task 3: Service worker

**Files:**
- Create: `sw.js`

**Interfaces:**
- Consumes: rutas `./`, `./index.html`, `./manifest.webmanifest`, íconos.
- Produces: `sw.js` registrado desde `index.html` en Task 4.

- [ ] **Step 1: Crear `sw.js`**

```js
const CACHE = 'granja-v1';
const ASSETS = [
  './',
  './index.html',
  './manifest.webmanifest',
  './icons/icon-192.png',
  './icons/icon-512.png',
  './icons/icon-maskable-512.png',
  './icons/apple-touch-icon-180.png'
];

self.addEventListener('install', function (e) {
  e.waitUntil(
    caches.open(CACHE)
      .then(function (c) { return c.addAll(ASSETS); })
      .then(function () { return self.skipWaiting(); })
  );
});

self.addEventListener('activate', function (e) {
  e.waitUntil(
    caches.keys()
      .then(function (keys) {
        return Promise.all(keys.filter(function (k) { return k !== CACHE; }).map(function (k) { return caches.delete(k); }));
      })
      .then(function () { return self.clients.claim(); })
  );
});

self.addEventListener('fetch', function (e) {
  var req = e.request;
  if (req.method !== 'GET') return;

  if (req.mode === 'navigate') {
    e.respondWith(
      fetch(req).then(function (res) {
        var copy = res.clone();
        caches.open(CACHE).then(function (c) { c.put('./index.html', copy); });
        return res;
      }).catch(function () {
        return caches.match('./index.html').then(function (r) { return r || caches.match('./'); });
      })
    );
    return;
  }

  e.respondWith(
    caches.match(req).then(function (cached) {
      var net = fetch(req).then(function (res) {
        if (res && res.ok) {
          var copy = res.clone();
          caches.open(CACHE).then(function (c) { c.put(req, copy); });
        }
        return res;
      }).catch(function () { return cached; });
      return cached || net;
    })
  );
});
```

- [ ] **Step 2: Verificar sintaxis**

Run: `node --check sw.js`
Expected: sin salida, exit 0.

- [ ] **Step 3: Commit**

```bash
git add sw.js && git commit -m "feat: service worker con precache y modo offline"
```

---

### Task 4: `index.html` — cabecera PWA, aviso de iPhone, persistencia y respaldo compartible

**Files:**
- Create: `index.html` (copia de `docs/prototipo-v1.html` + cambios)

**Interfaces:**
- Consumes: `manifest.webmanifest`, `icons/apple-touch-icon-180.png`, `sw.js`.
- Produces: la app completa en la raíz.

- [ ] **Step 1: Copiar el prototipo a la raíz**

Run: `cp docs/prototipo-v1.html index.html`

- [ ] **Step 2: Agregar las etiquetas de cabecera**

Después de `<meta name="viewport" ...>` insertar:

```html
<meta name="description" content="Administración de la granja familiar: animales, gallinas, dinero, horarios y guía. Funciona sin internet.">
<link rel="manifest" href="manifest.webmanifest">
<link rel="apple-touch-icon" href="icons/apple-touch-icon-180.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Mi granja">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="theme-color" content="#EEF2E8" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#14190F" media="(prefers-color-scheme: dark)">
```

- [ ] **Step 3: Agregar CSS de avisos y `touch-action`**

Antes de `</style>`:

```css
button{touch-action:manipulation}
.aviso{background:var(--acc);color:#2a2000;padding:12px 16px;font-size:14px;line-height:1.4}
.aviso[hidden]{display:none}
.aviso.err{background:var(--bad);color:#fff}
```

- [ ] **Step 4: Agregar los contenedores de aviso en el `<body>`**

Reemplazar `<main id="v"></main>` por:

```html
<div id="aviso" class="aviso" role="status" hidden></div>
<div id="err" class="aviso err" role="alert" hidden></div>
<main id="v"></main>
```

- [ ] **Step 5: Agregar estado de instalación y campo `persistente`**

Reemplazar:
```js
var K='granja-v1',S={};
try{S=JSON.parse(localStorage.getItem(K))||{}}catch(e){S={}}
S=Object.assign({animales:[],gallinas:0,huevos:{},mov:[],tareas:[],hechas:{}},S);
var tab='inicio',pend=null,q='';
```
por:
```js
var K='granja-v1',S={};
try{S=JSON.parse(localStorage.getItem(K))||{}}catch(e){S={}}
S=Object.assign({animales:[],gallinas:0,huevos:{},mov:[],tareas:[],hechas:{},persistente:false},S);
var tab='inicio',pend=null,q='';
var instalada=(window.matchMedia&&matchMedia('(display-mode: standalone)').matches)||window.navigator.standalone===true;
var esIOS=/iPad|iPhone|iPod/.test(navigator.userAgent)||(navigator.platform==='MacIntel'&&navigator.maxTouchPoints>1);
```

- [ ] **Step 6: Aviso visible cuando falla el guardado**

Reemplazar `function save(){...}` por:
```js
function save(){
  try{localStorage.setItem(K,JSON.stringify(S))}
  catch(e){var el=$('err');if(el){el.textContent='No se pudo guardar en este teléfono. Genera un respaldo.';el.hidden=false}}
}
```

- [ ] **Step 7: Cambiar el bloque de respaldo de Inicio**

En `vInicio()`, reemplazar el final del bloque de respaldo:
```js
'<textarea id="bk" placeholder="Aquí aparece o se pega el respaldo"></textarea><div class="row"><button class="p" onclick="expo()">Generar respaldo</button><button onclick="impo()">Restaurar</button></div><div id="bm" class="mut" role="status"></div></div>'
```
por:
```js
'<textarea id="bk" placeholder="Aquí aparece o se pega el respaldo"></textarea><div class="row"><button class="p" onclick="expo()">Compartir respaldo</button><button onclick="impo()">Restaurar</button></div><div id="bm" class="mut" role="status"></div><div id="pm" class="mut" style="margin-top:6px">'+persistTxt()+'</div></div>'
```

- [ ] **Step 8: Reemplazar `expo()` por la versión con `navigator.share` y portapapeles**

```js
function persistTxt(){
  if(!instalada)return '';
  return S.persistente?'Almacenamiento protegido por el sistema.':'Almacenamiento sin protección: mantén un respaldo.';
}
function expo(){
  var t=JSON.stringify(S),ta=$('bk'),msg=$('bm');
  if(ta)ta.value=t;
  if(navigator.share){
    navigator.share({title:'Respaldo Mi granja',text:t})
      .then(function(){msg.textContent='Respaldo compartido.'})
      .catch(function(e){if(e&&e.name==='AbortError')return;copiar(t,msg)});
  }else copiar(t,msg);
}
function copiar(t,msg){
  if(navigator.clipboard&&navigator.clipboard.writeText){
    navigator.clipboard.writeText(t)
      .then(function(){msg.textContent='Respaldo copiado al portapapeles.'})
      .catch(function(){copiarLegacy(t,msg)});
  }else copiarLegacy(t,msg);
}
function copiarLegacy(t,msg){
  var ta=$('bk');if(!ta)return;
  ta.value=t;ta.focus();ta.select();
  var ok=false;try{ok=document.execCommand('copy')}catch(e){}
  msg.textContent=ok?'Respaldo copiado al portapapeles.':'Respaldo generado. Copia el texto de la caja.';
}
```

- [ ] **Step 9: Agregar aviso de instalación, persistencia y registro del service worker**

Antes de `render();` (última línea del script):

```js
function pintarAviso(){
  var a=$('aviso');
  if(esIOS&&!instalada){
    a.innerHTML='<b>Para que no se borren tus datos:</b> toca <b>Compartir</b> → <b>Agregar a pantalla de inicio</b> y abre la app desde el ícono. Lo que anotes aquí en Safari no pasa a la app.';
    a.hidden=false;
  }else a.hidden=true;
}
function pedirPersistencia(){
  if(!navigator.storage||!navigator.storage.persist)return;
  navigator.storage.persisted().then(function(p){
    if(p){S.persistente=true;save()}
    else return navigator.storage.persist().then(function(ok){S.persistente=!!ok;save()});
  }).then(function(){var pm=$('pm');if(pm)pm.textContent=persistTxt()}).catch(function(){});
}
if(instalada&&navigator.storage&&navigator.storage.persist){
  document.addEventListener('pointerdown',function(){pedirPersistencia()},{once:true,passive:true});
}
if('serviceWorker' in navigator){
  window.addEventListener('load',function(){navigator.serviceWorker.register('./sw.js').catch(function(){})});
}
pintarAviso();
```

- [ ] **Step 10: Smoke test con Chromium headless**

Crear `/tmp/opencode/smoke.mjs` (no se commitea):

```js
import { spawn } from 'node:child_process';
import { mkdtempSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

const PORT = 9333, URL = process.argv[2] || 'http://127.0.0.1:8080/';
const profile = mkdtempSync(join(tmpdir(), 'granja-'));
const chrome = spawn('chromium', ['--headless=new','--no-sandbox','--disable-gpu',
  `--remote-debugging-port=${PORT}`,`--user-data-dir=${profile}`,'about:blank'], { stdio: 'ignore' });
const sleep = (ms) => new Promise(r => setTimeout(r, ms));
let page, ws, id = 0; const pending = new Map();
async function send(method, params = {}) {
  const i = ++id;
  ws.send(JSON.stringify({ id: i, method, params }));
  return new Promise((res, rej) => pending.set(i, { res, rej }));
}
async function evaluate(expr, awaitPromise = false) {
  const r = await send('Runtime.evaluate', { expression: expr, returnByValue: true, awaitPromise });
  if (r.exceptionDetails) throw new Error(JSON.stringify(r.exceptionDetails));
  return r.result.value;
}
try {
  let ok = false;
  for (let t = 0; t < 50 && !ok; t++) {
    try { const r = await fetch(`http://127.0.0.1:${PORT}/json/new?${encodeURIComponent(URL)}`, { method: 'PUT' }); page = await r.json(); ok = true; }
    catch { await sleep(200); }
  }
  ws = new WebSocket(page.webSocketDebuggerUrl);
  await new Promise(r => ws.addEventListener('open', r, { once: true }));
  ws.addEventListener('message', (e) => { const m = JSON.parse(e.data); if (m.id && pending.has(m.id)) { const p = pending.get(m.id); pending.delete(m.id); m.error ? p.rej(new Error(JSON.stringify(m.error))) : p.res(m.result); } });
  await send('Runtime.enable'); await send('Page.enable'); await send('Network.enable');
  await sleep(2500);

  const href = await evaluate("document.querySelector('link[rel=manifest]').getAttribute('href')");
  if (href !== 'manifest.webmanifest') throw new Error('manifest link: ' + href);
  const sw = await evaluate("navigator.serviceWorker.ready.then(r => r.active && r.active.state)", true);
  if (sw !== 'activated') throw new Error('sw state: ' + sw);
  const title = await evaluate('document.title');
  if (title !== 'Mi granja') throw new Error('title: ' + title);

  await send('Network.emulateNetworkConditions', { offline: true, latency: 0, downloadThroughput: 0, uploadThroughput: 0 });
  await send('Page.reload'); await sleep(2000);
  const offlineH1 = await evaluate("document.querySelector('h1') && document.querySelector('h1').textContent");
  if (offlineH1 !== 'Mi granja') throw new Error('offline h1: ' + offlineH1);
  console.log('offline: ok');
  await send('Network.emulateNetworkConditions', { offline: false, latency: 0, downloadThroughput: -1, uploadThroughput: -1 });

  await send('Network.setUserAgentOverride', { userAgent: 'Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.0 Mobile/15E148 Safari/604.1' });
  await send('Page.reload'); await sleep(1500);
  const banner = await evaluate("!document.getElementById('aviso').hidden");
  if (!banner) throw new Error('iPhone Safari: banner no visible');
  console.log('iphone safari banner: ok');

  await send('Page.addScriptToEvaluateOnNewDocument', { source: "Object.defineProperty(navigator,'standalone',{get:()=>true})" });
  await send('Page.reload'); await sleep(1500);
  const hidden = await evaluate("document.getElementById('aviso').hidden");
  if (!hidden) throw new Error('installed: banner debería ocultarse');
  console.log('installed banner hidden: ok');
  console.log('ALL OK');
} finally {
  try { ws && ws.close(); } catch {}
  chrome.kill();
  await sleep(300);
  rmSync(profile, { recursive: true, force: true });
}
```

Run:
```bash
cd ~/Downloads/files
python3 -m http.server 8080 --bind 127.0.0.1 >/tmp/opencode/http.log 2>&1 &
SRV=$!
sleep 1
node /tmp/opencode/smoke.mjs http://127.0.0.1:8080/
kill $SRV
```
Expected: `offline: ok`, `iphone safari banner: ok`, `installed banner hidden: ok`, `ALL OK`.

- [ ] **Step 11: Commit**

```bash
git add index.html && git commit -m "feat: app instalable con aviso de iPhone, persistencia y respaldo compartible"
```

---

### Task 5: README

**Files:**
- Create: `README.md`

- [ ] **Step 1: Crear `README.md`**

```md
# Mi granja

App de administración de la granja familiar. Funciona en Android e iPhone, sin internet y sin cuentas. Los datos se guardan solo en el teléfono.

## Enlace

https://jhonsjaramillof.github.io/granja/

## Instalar en Android (Chrome)

1. Abrir el enlace.
2. Menú (⋮) → **Instalar app** (o **Agregar a pantalla de inicio**).
3. Abrir siempre desde el ícono.

## Instalar en iPhone (Safari)

1. Abrir el enlace en **Safari**.
2. Tocar **Compartir** → **Agregar a pantalla de inicio** → **Agregar**.
3. Abrir siempre desde el ícono, no desde Safari.

> En iPhone la app instalada guarda los datos aparte de Safari. Lo que se anote en la pestaña de Safari **no** aparece en la app.

## Respaldo

Los datos viven solo en el teléfono. En **Inicio → Compartir respaldo** se envía el respaldo por WhatsApp, Notas o AirDrop. Para recuperarlo: pegar el texto en la caja y tocar **Restaurar**.

## Actualizar la app

1. Editar `index.html`.
2. Subir la versión de `CACHE` en `sw.js` (`granja-v1` → `granja-v2`).
3. `git add -A && git commit -m "..." && git push`.
4. Esperar 1–2 minutos a que GitHub Pages publique.
```

- [ ] **Step 2: Commit**

```bash
git add README.md && git commit -m "docs: README con instrucciones de instalación y actualización"
```

---

### Task 6: Publicar en GitHub Pages

**Files:** ninguno nuevo.

- [ ] **Step 1: Asegurar rama `main`**

Run: `cd ~/Downloads/files && git branch -M main && git branch --show-current`
Expected: `main`

- [ ] **Step 2: Crear el repo y subir**

Run: `gh repo create granja --public --source=. --remote=origin --push`
Expected: `✓ Created repository jhonsjaramillof/granja on GitHub` y push a `main`.

- [ ] **Step 3: Activar GitHub Pages desde la raíz de `main`**

Run:
```bash
gh api --method POST repos/jhonsjaramillof/granja/pages -f "source[branch]=main" -f "source[path]=/"
```
Expected: JSON con `"html_url": "https://jhonsjaramillof.github.io/granja/"` (o el `status` de la página).

- [ ] **Step 4: Esperar y verificar que el sitio responde**

Run:
```bash
for i in $(seq 1 30); do code=$(curl -s -o /dev/null -w '%{http_code}' https://jhonsjaramillof.github.io/granja/); [ "$code" = 200 ] && break; sleep 5; done; echo $code
curl -s -o /dev/null -w '%{http_code}\n' https://jhonsjaramillof.github.io/granja/manifest.webmanifest
curl -s -o /dev/null -w '%{http_code}\n' https://jhonsjaramillof.github.io/granja/sw.js
```
Expected: `200` en las tres.

- [ ] **Step 5: Smoke test contra la URL publicada**

Run: `node /tmp/opencode/smoke.mjs https://jhonsjaramillof.github.io/granja/`
Expected: `ALL OK`.

---

## Notas de verificación final

- Probar en el teléfono: abrir la URL, instalar, poner modo avión, abrir desde el ícono, anotar algo, cerrar, volver a abrir → el dato sigue.
- Probar respaldo → restaurar en el mismo teléfono.
