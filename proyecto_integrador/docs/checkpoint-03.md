# Checkpoint del Proyecto Integrador

**Equipo:** Pedro Pablo Pool Ché (`XxZoroxX10`) y Armando Chim Dominguez (`BrokeniGS`)  
**Dominio:** Tablero → Tarea, adaptado a reportes ciudadanos  
**Checkpoint:** 03  
**Hito en curso:** 4 (ensayo y cierre)  
**Fecha:** 08/12/2026  
**Repositorio:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/tree/main/proyecto_integrador

---

## 1. Hecho (con evidencia)

- [x] Hito 3 cerrado: SQLite + SQLAlchemy + Alembic, transacción con rollback, búsqueda parametrizada, CORS con lista blanca — evidencia: tag `v0.3-hito3`, 30/30 pruebas.
- [x] SPA en `frontend/` servida en `/`: login/registro, tableros con búsqueda, crear tablero, reportes del tablero seleccionado, crear reporte, eliminar con confirmación y mensajes para 401/403/422 — evidencia: `frontend/app.js`, prueba `test_spa_se_sirve_en_la_raiz`.
- [x] `/health` consulta la base (`SELECT 1`) y responde 503 si falla — evidencia: `test_health_consulta_la_base`.
- [x] Dockerfile (`python:3.12-slim`, usuario `appuser`, `HEALTHCHECK`) + `start.sh` (migra, siembra y arranca) + `.dockerignore` + `.env.example` con `ENTORNO` y `PORT`.
- [x] Flujo E2E de 7 pasos en `tests/test_e2e.py` y colección Newman en `e2e/coleccion_e2e.json`.

**Tag o commit actual:** `v0.3-hito3` + commits del Hito 4 en `main`  
**Pruebas en verde:** objetivo 34/34 (30 de los Hitos 1–3 ya verificadas; las 4 del Hito 4 se confirman en el ensayo)  
**OpenAPI:** `http://127.0.0.1:8000/docs` al levantar el proyecto

## 2. Siguiente

1. [ ] Correr `pytest -q` completo (34) y la colección Newman contra el servidor.
2. [ ] `docker build` y `docker run --env-file .env` en una máquina limpia y recorrer la SPA dentro del contenedor.
3. [ ] Ensayar la demo de 5 minutos con el guion del README (ambos integrantes hablan).
4. [ ] Crear el tag `v1.0-final` sobre el commit de la demo.

**Fecha estimada de cierre:** sesión 40

## 3. Bloqueo

**Sin bloqueos por ahora.**

Riesgo de cierre: si Docker no está disponible en el equipo de la demo, se usa la opción local (`uvicorn`, mismo guion) y se graba un video de respaldo.

## 4. Demo de 3 minutos

1. Abrir `/health` (`{"status":"ok","db":"ok"}`) y la SPA en `/`.
2. Registrarse e iniciar sesión.
3. Crear el tablero "Colonia Centro".
4. Crear un reporte (bache) y ver cómo sube el contador del tablero.
5. Eliminar el reporte con confirmación: la lista se actualiza sin recargar.
6. En "Pruebas de seguridad (demo)": pedir tableros sin token (401) y abrir un tablero ajeno (403).

## 5. Evidencia de pruebas

```text
Hito 3 (verificado): 30 passed
Hito 4: pytest -q -> se pega aquí el resultado del ensayo (objetivo: 34 passed)
```

## 6. Preguntas para el docente

- ¿La demo puede ser local con Docker o se requiere URL pública (Codespaces/Render)?
- ¿La colección Newman cuenta como evidencia E2E adicional o basta con `tests/test_e2e.py`?

## 7. Compromiso del equipo

- [ ] Ambos revisaron este checkpoint.
- [x] El siguiente paso tiene responsable y fecha (sesión 40).
- [x] El repositorio está actualizado y el tag/commit es accesible.

**Firmas:** Pedro Pablo Pool Ché · Armando Chim Dominguez
