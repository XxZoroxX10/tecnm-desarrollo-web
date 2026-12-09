# Bitácora de la Sesión 39 — Monitoreo, Métricas de Salud (/health) y Profiling Web

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 08/12/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu healthcheck se verá así

> Llegué al resultado completo en Colab: 3/3 casos en verde. `/health` comprueba SQLite con `SELECT 1` y responde 200 con `{"status":"ok","db":"ok","version":"1.0.0"}`; con `?simular_fallo=true` responde 503; `/api/metricas` devuelve uptime, versión, peticiones y tiempo promedio.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. El servicio sano responde 200
✅ 02. El fallo simulado responde 503
✅ 03. Las métricas están disponibles
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] El servicio sano responde 200 → HTTP 200
- [x] El fallo simulado responde 503 → HTTP 503
- [x] Las métricas están disponibles → HTTP 200

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI en Google Colab (Python 3.13) con SQLite (`sqlite3` de la biblioteca estándar) |
| **Rol** | Ingeniero de operaciones (SRE) que diseña el healthcheck de una API |
| **Especificación** | GET /health → 200 `{"status":"ok","db":"ok","version":"1.0.0"}` tras un `SELECT 1`; GET /health?simular_fallo=true → 503 `{"status":"error","db":"error"}` sin detalles internos; GET /api/metricas → 200 con `uptime`, `version`, `peticiones`, `errores_5xx` y `tiempo_promedio_ms`; middleware que mide cada petición y agrega `X-Tiempo-Respuesta-ms` |
| **Output** | Un solo archivo `app.py` |

### Prompt que utilicé

```text
Rol: ingeniero de operaciones.
Contexto: un balanceador debe saber si la API puede atender, no solo si el proceso vive.
Escribe app.py (FastAPI) con:
- GET /health: hace SELECT 1 en SQLite (salud.db) y responde 200 {"status":"ok","db":"ok","version":"1.0.0"}.
- Si se pasa ?simular_fallo=true, o la base falla, responde 503 {"status":"error","db":"error","version":"1.0.0"} sin mostrar el error.
- Un middleware que cuente peticiones, errores 5xx y tiempo, y agregue la cabecera X-Tiempo-Respuesta-ms.
- GET /api/metricas con uptime, version, peticiones, errores_5xx y tiempo_promedio_ms.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> Un healthcheck útil comprueba **las dependencias críticas** (aquí la base), pero debe ser **barato**: un `SELECT 1`, nunca un recorrido de tablas, porque el balanceador lo llama cada pocos segundos.
>
> Decisiones:
> - **503 y no 500** cuando la base falla: el proceso está vivo, pero no puede atender. El balanceador lo saca de rotación.
> - **El cuerpo del 503 no trae el error** de SQLite: el detalle se queda en el servidor.
> - **Middleware de profiling**: además de lo que pedía el contrato, mide cada petición y la expone en una cabecera, y las métricas incluyen el tiempo promedio y los 5xx.
> - Este mismo `/health` con `SELECT 1` lo llevé al proyecto integrador, y el `HEALTHCHECK` del Dockerfile lo consulta.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Hallazgos:
>
> 1. **`sqlite3.connect` crea el archivo si no existe**, así que el `SELECT 1` casi nunca falla con SQLite; por eso el contrato pide el parámetro `simular_fallo` para demostrar el 503.
> 2. **Las métricas viven en memoria** y se reinician con el proceso; con varios procesos (gunicorn) cada uno tendría su propio contador. En producción las exportaría a Prometheus.
>
> Lo que haría distinto: separar *liveness* (`/health/live`, sin base) de *readiness* (`/health/ready`, con base), como lo esperan Kubernetes y Render.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/94803589a3f148dccf0755b45b9f47c2d966eb15
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion39/sesion39_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion39.html

---
**Firma digital:** `XxZoroxX10`
