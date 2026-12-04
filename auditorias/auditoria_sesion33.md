# Bitácora de la Sesión 33 — Servidores ASGI / WSGI en Producción (Uvicorn / Nginx)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu configuración de producción se verá así

> Llegué al resultado completo después de una corrección: 3/3 comprobaciones de archivos y 1/1 de la fórmula en verde. Gunicorn usa `2 × CPU + 1` workers Uvicorn, Nginx hace de proxy inverso con `gzip` y límite de cuerpo, y `start.sh` arranca sin recarga automática.

```text
✅ Gunicorn usa la fórmula de workers
✅ Nginx hace proxy y limita el cuerpo
✅ Arranque de producción sin reload
------------------------------------------------------------------------------
RESULTADO: 3/3 comprobaciones correctas. ¡Resultado logrado!

✅ La fórmula de workers es la esperada
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] Gunicorn usa la fórmula de workers
- [x] Nginx hace proxy y limita el cuerpo
- [x] Arranque de producción sin reload
- [x] La fórmula de workers es la esperada

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | API FastAPI en `app.py`; producción con Gunicorn como gestor de procesos, workers Uvicorn y Nginx como proxy inverso |
| **Rol** | Ingeniero de despliegue que prepara la configuración de producción |
| **Especificación** | `gunicorn_conf.py` con `workers = 2 * cpu_count() + 1`, `worker_class = "uvicorn.workers.UvicornWorker"`, `bind` en `127.0.0.1:8000` y `timeout`; `nginx.conf` con `listen 80`, `upstream api` (127.0.0.1:8000) con `proxy_pass http://api`, `gzip on`, `client_max_body_size` y encabezados `X-Forwarded-*`; `start.sh` que arranca Gunicorn sin `--reload` |
| **Output** | `gunicorn_conf.py`, `nginx.conf` y `start.sh` |

### Prompt que utilicé

```text
Rol: ingeniero de despliegue.
Contexto: API FastAPI (app.py, objeto app) que va a producción en un servidor Linux.
- gunicorn_conf.py: workers = 2 * multiprocessing.cpu_count() + 1; worker_class = "uvicorn.workers.UvicornWorker"; bind = "127.0.0.1:8000"; timeout 30; logs a stdout.
- nginx.conf: upstream api { server 127.0.0.1:8000; }; server con listen 80; proxy_pass http://api; encabezados Host, X-Real-IP, X-Forwarded-For y X-Forwarded-Proto; gzip on; client_max_body_size 1m.
- start.sh: bash con set -euo pipefail que ejecuta exec gunicorn -c gunicorn_conf.py app:app, sin recarga automática.
Devuelve los tres archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> En producción hay tres piezas: **Nginx** recibe el tráfico, **Gunicorn** administra los procesos y cada **worker Uvicorn** ejecuta la app asíncrona.
>
> Decisiones:
> - **`workers = 2 × CPU + 1`**: es la regla práctica; mientras un worker espera E/S, otro usa el CPU.
> - **`bind` en `127.0.0.1`**: Gunicorn no queda expuesto a internet; solo Nginx le habla.
> - **`upstream api`**: le pongo nombre al backend; si agrego otro servidor, Nginx reparte la carga.
> - **`client_max_body_size 1m`** y **`gzip on`**: limita cuerpos enormes y comprime respuestas JSON.
> - **`X-Forwarded-*`**: sin ellos la app vería siempre la IP de Nginx y no la del cliente.
> - **`exec` en `start.sh`**: Gunicorn reemplaza al script y recibe directamente `SIGTERM` para apagarse ordenadamente.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> Aquí sí tuve un fallo real:
>
> 1. **"Arranque de producción sin reload" salió en rojo** la primera vez, aunque el comando no usaba `--reload`. El problema era un comentario en `start.sh` que mencionaba la opción `--reload` para explicar que no se usa: el verificador busca el texto prohibido en todo el archivo, comentarios incluidos. Reescribí el comentario sin esa cadena ("sin recarga automática") y volví a ejecutar: 3/3 + 1/1.
> 2. Me quedó claro que un verificador que revisa texto no distingue intención; a veces hay que escribir los comentarios pensando también en las herramientas que leen el archivo.
>
> Lo que haría distinto: agregaría HTTPS con Let's Encrypt en Nginx (`listen 443 ssl`) y una redirección desde el puerto 80.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/34d2bad2c6ac9e432f76566111be307c5c92c274
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion33/sesion33_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion33.html

---
**Firma digital:** `XxZoroxX10`
