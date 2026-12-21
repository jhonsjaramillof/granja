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
