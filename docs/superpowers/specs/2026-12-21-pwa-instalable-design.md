# Diseño: app de granja instalable (PWA) para Android e iPhone

Fecha: 2026-12-21
Estado: aprobado para implementación

## 1. Problema

Existe un prototipo de una sola página (`docs/prototipo-v1.html`) que guarda todo en
`localStorage`. Funciona en el navegador, pero:

- No tiene `manifest`, así que no se puede instalar con ícono y nombre.
- No tiene service worker, así que sin internet no abre.
- En iPhone, la app instalada usa un almacenamiento **separado** del de Safari. Si un
  usuario anota datos en la pestaña de Safari y después instala la app, esos datos no
  aparecen y parece que se perdieron.

## 2. Decisiones

| Tema | Decisión |
|---|---|
| Tipo de app | PWA estática, sin build, sin dependencias |
| Datos | Solo en el teléfono, `localStorage`. Sin nube, sin cuentas, sin servidor |
| Sincronización | Ninguna. Cada primo lleva sus propios registros |
| Alojamiento | GitHub Pages, repo público `granja` |
| Código | `index.html` autocontenido (HTML + CSS + JS en un archivo) |

## 3. Estructura

```
/                       raíz del repo = raíz del sitio publicado
├── index.html
├── sw.js
├── manifest.webmanifest
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   └── apple-touch-icon-180.png
├── docs/
│   ├── app-granja-proyecto.md
│   ├── prototipo-v1.html
│   └── superpowers/specs/2026-12-21-pwa-instalable-design.md
└── README.md
```

`index.html` es la app. Los otros archivos existen porque el navegador los pide por
ruta separada: el manifest y el service worker no pueden ir dentro del HTML.

## 4. Componentes

### 4.1 `index.html`

Misma lógica y mismas vistas que el prototipo (Inicio, Animales, Gallinas, Dinero,
Horarios, Guía). Cambios:

**Cabecera**
- `<link rel="manifest" href="manifest.webmanifest">`
- `<link rel="apple-touch-icon" href="icons/apple-touch-icon-180.png">`
- `<meta name="apple-mobile-web-app-capable" content="yes">`
- `<meta name="apple-mobile-web-app-title" content="Mi granja">`
- `<meta name="apple-mobile-web-app-status-bar-style" content="default">`
- `<meta name="mobile-web-app-capable" content="yes">`
- `theme-color` claro (`#EEF2E8`) y oscuro (`#14190F`) con `media`

**Detección de instalación**
- `instalada = matchMedia('(display-mode: standalone)').matches || navigator.standalone === true`
- `esIOS = /iPad|iPhone|iPod/.test(navigator.userAgent) || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1)`

Si `esIOS && !instalada`, se muestra un aviso fijo sobre el contenido con las
instrucciones de "Compartir → Agregar a pantalla de inicio" y la advertencia de que
los datos de Safari no pasan a la app.

**Persistencia**
- Si `instalada`, se llama `navigator.storage.persist()` una vez, tras la primera
  interacción del usuario. El resultado se guarda en `S.persistente` y se muestra en
  Inicio como texto discreto ("Almacenamiento protegido" / "Sin protección").

**Respaldo**
- "Compartir respaldo": usa `navigator.share({ text })` si existe (iPhone abre
  WhatsApp, Notas, AirDrop). Si no, `navigator.clipboard.writeText()`. Si tampoco,
  `document.execCommand('copy')`.
- "Restaurar": sigue siendo pegar el texto en un `textarea`.
- El formato del respaldo no cambia: JSON del objeto de estado.

**Detalles**
- `touch-action: manipulation` en `button`.
- Se mantiene la confirmación en dos toques para borrar.

### 4.2 `sw.js`

- Precache en `install`: `./`, `./index.html`, `./manifest.webmanifest`, los 4 íconos.
- Estrategia: *stale-while-revalidate* para el shell; navegación (`mode: navigate`)
  responde con `index.html` desde caché cuando no hay red.
- `activate`: borra las cachés con nombre distinto al actual.
- `self.skipWaiting()` + `clients.claim()` para que la versión nueva entre en la
  próxima apertura, sin recargar a mitad de uso.
- Nombre de caché versionado (`granja-v1`, `granja-v2`, …). Subir la versión en cada
  despliegue es parte del procedimiento de publicación.

### 4.3 `manifest.webmanifest`

`name`, `short_name` ("Mi granja"), `start_url: "./"`, `scope: "./"`,
`display: "standalone"`, `background_color`, `theme_color`, `lang: "es"`,
`dir: "ltr"`, íconos 192/512 y una variante `purpose: "maskable"`.

### 4.4 Íconos

Generados desde un SVG propio (cuadrado verde redondeado con un huevo crema) con
`rsvg-convert`. El maskable lleva margen interior para que Android no recorte el
contenido.

## 5. Flujo de datos

1. Al abrir, se lee `localStorage['granja-v1']` y se mezcla con el estado por defecto.
2. Cada acción muta `S` y llama `save()` (escritura sincrónica completa).
3. `render()` vuelve a pintar la vista activa.
4. El service worker no toca datos: solo sirve archivos.

Sin cambios respecto al prototipo. El volumen de datos es de kilobytes.

## 6. Manejo de errores

- `localStorage` lleno o bloqueado: `save()` ya captura la excepción y no rompe la UI.
  Se agrega un aviso visible cuando falla, porque perder datos en silencio es peor.
- Service worker no soportado: la app funciona igual, solo sin modo offline.
- `navigator.share()` cancelado por el usuario: se ignora, sin mensaje de error.
- Respaldo inválido al restaurar: mensaje "Ese texto no es un respaldo válido".

## 7. Verificación

1. `python3 -m http.server` en la raíz y abrir en el navegador de escritorio.
2. Confirmar en DevTools que el service worker queda `activated` y que
   `manifest.webmanifest` parsea sin errores.
3. Poner la red en "Offline" y recargar: la app debe abrir completa.
4. Revisar el modo responsive a 390×844 (iPhone) y 360×800 (Android).
5. Probar respaldo → restaurar en el mismo navegador.
6. Tras publicar, abrir el enlace en el iPhone y verificar el aviso de instalación.

## 8. Fuera de alcance

- Sincronización entre teléfonos.
- Notificaciones push.
- Fotos.
- Funciones nuevas (vacunas, partos, leche, cultivos).

## 9. Riesgo conocido

iOS puede desalojar datos bajo presión de almacenamiento, incluso en apps instaladas.
`persist()` reduce el riesgo pero no lo elimina. El respaldo compartible es la red de
seguridad y el README debe decirlo en una línea.
