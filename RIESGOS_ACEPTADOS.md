# Riesgos aceptados

| Riesgo | Por qué lo aceptamos hoy | Qué haríamos con una semana |
|---|---|---|

| Riesgo | Por qué se acepta hoy | Cómo se cierra |
|---|---|---|
| Sin header `frame-ancestors` real | GitHub Pages no permite headers propios. El bloqueo por JS cubre el caso con JavaScript prendido | Cloudflare delante de Pages, o mover el front a un hosting con headers |
| El tope por IP se esquiva con muchas IP | Sube bastante el costo del ataque. Un tope más bajo trabaría a todo un lugar detrás de una sola IP, como Fardo House | Mail confirmado con SMTP propio y Turnstile en el registro |
| Registro sin captcha ni confirmación de mail | Hoy no hay SMTP propio y el de Supabase solo manda al equipo | Igual que arriba |
