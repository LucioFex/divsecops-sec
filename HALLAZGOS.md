# Hallazgos

Uno por bloque, con el formato de `plantillas/hallazgo.md` del repo del cerebro. El título dice el impacto, no la técnica.

| ID | Título | Encontrado por | Severidad | Estado | Dueño |
|---|---|---|---|---|---|
| H1 | Un sitio ajeno puede meter la tienda (y el panel admin) en un iframe y hacer clickjacking | FaradAI #1 y #3 | Baja | Cerrado (front #8) | Luciano |
| H2 | La CI no estaba auditada contra ataques de cadena de suministro | FaradAI #2 | Baja | Cerrado (front #8, back #4) | Luciano |
| H3 | Si alguien altera el bundle publicado, el navegador lo ejecuta igual (sin SRI) | FaradAI #4 | Baja | Cerrado (front #8) | Luciano |
| H4 | 22 cuentas truchas dejan un producto sin stock durante 15 minutos | Nosotros, en los logs | Media | Cerrado (back #4) | Luciano |

## H1. Clickjacking sobre la tienda y el panel admin

- **Fuente:** informe de FaradAI (2026-12-12 15:06, hallazgos #1 y #3, CWE-1021).
- **Causa:** GitHub Pages no deja mandar `X-Frame-Options` ni `frame-ancestors`, y la CSP por `<meta>` no puede llevar `frame-ancestors`.
- **Fix:** `src/main.tsx` detecta que corre dentro de un iframe, intenta salir a la ventana de arriba y no dibuja la app.
- **Verificación:** iframe a la tienda desde example.org en Chrome: queda vacío. La tienda fuera del iframe carga normal.
- **Pendiente:** el header real exige otro hosting. Ver RIESGOS_ACEPTADOS.

## H2. CI sin auditar

- **Fuente:** FaradAI #2, marcado por ellos como teórico y sin prueba.
- **Estado previo:** Actions fijadas por SHA, `permissions: contents: read` y nada de `pull_request_target`.
- **Fix:** `persist-credentials: false` en todos los checkout de front y back, y un chequeo de SRI en `pages.yml` antes de publicar.

## H3. Sin Subresource Integrity

- **Fuente:** FaradAI #4 (CWE-353).
- **Fix:** `scripts/sri.mjs` corre después de `vite build` y agrega `integrity` sha384 al JS y al CSS, calculado sobre los archivos de `dist`. Con `--verificar` falla si falta o no coincide, y lo corre la CI.
- **Verificación:** el HTML publicado trae los dos integrity, y la verificación falla si se altera un hash.

## H4. Acaparamiento de stock con cuentas truchas

- **Fuente:** nuestros logs de Supabase. El informe de FaradAI no lo trae.
- **Qué pasó:** a las 13:48 el escáner creó 22 cuentas en un minuto (`example.com`) y cada una reservó 1 unidad. Auriculares de 8 a 0, controles de 12 a 3 y joysticks de 6 a 3. La regla de una pending por usuario se cumplía, pero el stock vencido volvía recién con la próxima compra.
- **Fix (migración `20261212183000_remediacion_acaparamiento.sql`):**
  - Reserva de 10 minutos.
  - `pg_cron` corre `private.release_expired()` cada minuto.
  - Como mucho 5 reservas vivas por IP (hash en `private.checkout_ip`).
- **Verificación:** 10 pruebas nuevas en `ataques.sh` (59 en verde). En producción el cron corrió a las 15:38 y liberó la última reserva vencida.

## Lo que el escáner probó y la base rechazó

Fuerza bruta de login (103 fallos y después 429 del rate limit de Auth), IDOR sobre perfiles, pedidos y cupones, cambios de precio, borrado de reseñas ajenas, path traversal en Storage, funciones internas, GraphQL y la API admin de Auth. También creó como admin un producto con un intento de XSS (14:03) y lo desactivó. React escapa el texto y el producto quedó inactivo.
