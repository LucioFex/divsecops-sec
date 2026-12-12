# diVSecOps: seguridad

Lo operativo de seguridad del día: threat model, registro de hallazgos y evidencias. Las herramientas (`preauditoria.sh`, banco de pruebas SQL) viven en el repo del cerebro, `LucioFex/divSecOps`, en `herramientas/`.

| Archivo | Qué es | Cuándo |
|---|---|---|
| `THREAT_MODEL.md` | Las 4 preguntas de Shostack aplicadas a nuestra app | 11:00 a 11:15, y se revisa a las 13:30 y a las 17 |
| `HALLAZGOS.md` | Cada hallazgo, nuestro o de Faraday y Safe U, con severidad, evidencia, fix y verificación | Desde la preauditoría de las 13:30 |
| `evidencias/` | Capturas y requests (sin tokens reales) | Durante la auditoría |
| `RIESGOS_ACEPTADOS.md` | Lo que no cerramos hoy, por qué, y qué haríamos con una semana | 18:30 |

Severidades y estados con el vocabulario de Faraday: critical, high, medium, low, informational. open, closed, re-opened, risk-accepted.
