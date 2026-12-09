# Bitácora de la Sesión 38 — Tareas en Segundo Plano (Background Tasks) Asíncronas

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 08/12/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu tarea en segundo plano se verá así

> Llegué al resultado completo en Colab: 3/3 casos HTTP y 2/2 comprobaciones en verde. `POST /api/reportes` responde 202 con `en_proceso` antes de hacer el trabajo; la tarea en segundo plano escribe el email en `reportes.log` y la consulta posterior devuelve `completado`.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. El reporte se acepta de inmediato
✅ 02. La tarea se consulta por id
✅ 03. Una tarea inexistente es 404
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!
✅ El trabajo quedó registrado en el log
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
✅ Se usa BackgroundTasks
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!

$ cat reportes.log
ana@ejemplo.com
```

## 2. Criterios de aceptación

- [x] El reporte se acepta de inmediato → HTTP 202
- [x] La tarea se consulta por id → HTTP 200
- [x] Una tarea inexistente es 404 → HTTP 404
- [x] El trabajo quedó registrado en el log
- [x] Se usa BackgroundTasks

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI con Pydantic v2 en Google Colab (Python 3.13); verificación con TestClient |
| **Rol** | Desarrollador backend que separa la respuesta HTTP del trabajo pesado |
| **Especificación** | POST /api/reportes con `{"email"}` → 202 `{"tarea_id","estado":"en_proceso"}`; el trabajo se agenda con `BackgroundTasks.add_task` y escribe el email en `reportes.log`; GET /api/reportes/{tarea_id} → 200 con `completado`; id inexistente → 404; email validado (422 si no tiene forma de correo) |
| **Output** | Un solo archivo `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend en FastAPI.
Contexto: generar un reporte tarda; el cliente no debe esperar.
Escribe app.py con:
- POST /api/reportes que recibe {"email"} (validado con un patrón simple), responde 202 con {"tarea_id": "r1", "estado": "en_proceso"} y agenda el trabajo con BackgroundTasks.add_task.
- El trabajo simula una pausa, agrega el email a reportes.log y marca la tarea como "completado" (o "error" si falla).
- GET /api/reportes/{tarea_id} devuelve {"tarea_id", "estado"} o 404 si no existe; no expone el email.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> La idea clave: **el 202 sale antes de que el trabajo termine**. `BackgroundTasks` ejecuta la función *después* de enviar la respuesta, en el mismo proceso.
>
> Decisiones:
> - **Estado `error`**: si la tarea falla, el estado lo dice; el cliente no se queda con un `en_proceso` eterno.
> - **Candado (`threading.Lock`)** al escribir el log: las tareas síncronas corren en un pool de hilos y dos podrían escribir a la vez.
> - **El GET no devuelve el email**: consultar el estado no debe filtrar datos personales.
> - Validé el email con un **patrón simple** en vez de `EmailStr`, para no depender de `email-validator`.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Hallazgos:
>
> 1. **En `TestClient` la tarea ya terminó** cuando llega el segundo caso, porque el cliente de pruebas espera a las tareas en segundo plano antes de devolver la respuesta. Con un servidor real, una consulta inmediata podría ver todavía `en_proceso`.
> 2. **El diccionario `tareas` vive en memoria**: si el servidor se reinicia, se pierde el estado. Para trabajos largos o críticos usaría una cola (Celery/RQ) y guardaría el estado en la base.
>
> Lo que haría distinto: medir el tiempo de respuesta del POST (debe ser de milisegundos) frente al tiempo del trabajo (0.3 s) para demostrarlo con números.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/ee0735232eacdcab883302e99f13fbd9dd2e92a3
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion38/sesion38_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion38.html

---
**Firma digital:** `XxZoroxX10`
