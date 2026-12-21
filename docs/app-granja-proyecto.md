# App de administración de granja familiar

Documento de resumen del proyecto: qué se quiere, qué se decidió y qué sigue.

## 1. Contexto

- App para uso de la familia.
- Granja mixta: cerdos, vacas, gallinas y, a veces, cultivos.
- El internet falla mucho, así que la app debe funcionar **sin conexión**.
- En la familia hay un primo que usa iPhone, por lo que la app debe servir en Android y en iPhone.
- Se quiere que use **poco almacenamiento** y que **no dependa de la nube**.

## 2. Decisiones tomadas

| Tema | Decisión |
|---|---|
| Tipo de app | PWA (página web instalable), un solo código para Android y iPhone |
| Datos | Se guardan solo en cada teléfono |
| Nube / servidor | Descartado (se evaluó Firebase y Supabase y no se usarán) |
| Sincronización entre teléfonos | Por ahora no; cada celular tiene sus propios datos |
| Enciclopedia | Solo fichas precargadas, sin IA, para que funcione sin internet |
| Primer paso | Prototipo funcional para probar en el celular |

## 3. Funciones

### Incluidas en el prototipo

1. **Inicio:** resumen del día (huevos de hoy, gallinas, animales, balance del mes, tareas pendientes) y respaldo de datos.
2. **Animales:** vacas por ficha y cerdos por lote (nombre o lote, cantidad, nota).
3. **Gallinas:** contador de gallinas, contador de huevos por día e historial de los últimos 7 días.
4. **Dinero:** gastos e ingresos con totales.
5. **Horarios:** tareas diarias con hora y casilla de "hecho" que se reinicia cada día.
6. **Guía (enciclopedia):** fichas de cerdos, vacas, gallinas y cultivos, con buscador.

### Ideas para más adelante

- Vacunas y partos con recordatorios.
- Producción de leche por vaca.
- Peso y fecha de venta por lote de cerdos.
- Módulo de cultivos con siembras y cosechas.
- Gráficos de producción y rentabilidad por especie.
- Más fichas en la guía, con notas propias de la familia.
- Sincronización entre teléfonos (ver sección 5).

## 4. Cómo funciona una PWA

1. La app se sube a un sitio web (hay opciones gratuitas como GitHub Pages o Netlify).
2. Cada persona abre el enlace una vez en el celular, con internet.
3. La instala desde el navegador: "Instalar app" en Android, o "Agregar a pantalla de inicio" desde Safari en iPhone.
4. Queda un ícono como cualquier app y funciona sin internet.

**Ventajas:** un solo código para todos los teléfonos, sin tiendas de apps ni cuentas de pago, y se actualiza sola cuando hay internet.

**Limitaciones:** necesita internet la primera vez y para actualizar; en iPhone hay que instalarla desde Safari y usarla desde el ícono para que el sistema no borre los datos.

## 5. Sincronización: opciones evaluadas

- **Nube (Firebase o Supabase):** sincroniza solo cuando hay internet. Descartada porque no quieren nada en la nube.
- **Por archivo pequeño:** la app genera un archivo con los cambios recientes, se envía por WhatsApp, Bluetooth o AirDrop y el otro teléfono lo fusiona. Funciona en Android y iPhone. Queda como opción futura.
- **Automática entre teléfonos (Nearby Share):** solo sería posible en Android con una app nativa, y dejaría fuera al iPhone.

## 6. Respaldo de datos

Como los datos viven solo en el teléfono, el prototipo incluye en **Inicio**:

- **Generar respaldo:** crea un texto con todos los datos para guardarlo (por ejemplo, en una nota).
- **Restaurar:** pegando ese texto se recuperan los datos en el mismo teléfono o en otro.

## 7. Datos que guarda la app

- Animales: especie, nombre o lote, cantidad, nota.
- Gallinas: número actual y huevos por fecha.
- Movimientos: tipo (gasto o ingreso), concepto, monto y fecha.
- Tareas: hora, descripción y registro diario de cumplimiento.

Todo es texto y ocupa muy poco espacio. Las fotos se dejan fuera para no gastar almacenamiento.

## 8. Prototipo

- Enlace: https://claude.ai/artifact/SNJjdd4h1Uc4jY3mChjbff
- Archivo para abrir en el computador: `granja.html`

**Nota:** en el prototipo publicado los datos se guardan en el navegador del teléfono. La instalación como app con funcionamiento 100 % sin internet se hace cuando el archivo esté alojado en su propio sitio.

## 9. Próximos pasos

1. Probar el prototipo en los celulares de la familia y anotar qué falta o sobra.
2. Ajustar las fichas de la guía con el conocimiento propio de la granja.
3. Subir la app a un sitio gratuito para instalarla y que funcione sin internet.
4. Decidir si más adelante se agrega sincronización por archivo.

> Las fichas de la guía son datos generales. Las vacunas y los tratamientos dependen de la zona: ante señales de alerta, consultar siempre a un veterinario.
