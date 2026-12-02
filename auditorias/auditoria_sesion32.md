# Bitácora de la Sesión 32 — Despliegue en la Nube (Render / Codespaces) y Env Vars

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu configuración se verá así

> Llegué al resultado completo: 1/1 caso HTTP y 1/1 + 2/2 comprobaciones en verde. La configuración sale de variables de entorno, la app falla de inmediato si faltan `DATABASE_URL` o `SECRET_KEY`, y `/api/config` no expone secretos.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 1 casos · app.py
==============================================================================
✅ 01. La configuración no secreta se expone
------------------------------------------------------------------------------
RESULTADO: 1/1 casos correctos. ¡Resultado logrado!

✅ La configuración obligatoria falla rápido
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!

✅ Variables documentadas
✅ .env fuera del repositorio
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] La configuración no secreta se expone → HTTP 200
- [x] La configuración obligatoria falla rápido
- [x] Variables documentadas
- [x] .env fuera del repositorio

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI desplegable en Render/Codespaces; configuración solo por variables de entorno (12-factor) |
| **Rol** | Desarrollador backend que maneja secretos sin escribirlos en el código |
| **Especificación** | `config.py` con `cargar_config()` que exige `DATABASE_URL` y `SECRET_KEY` (si faltan → `RuntimeError`), valida `ENTORNO` y `DEBUG`; `app.py` carga la config al importar y expone `GET /api/config` → `{"entorno","debug"}` sin secretos; `.env.example` documenta las variables sin valores reales; `.gitignore` excluye `.env` |
| **Output** | `config.py`, `.env.example`, `.gitignore` y `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend que sigue 12-factor (configuración en el entorno).
Contexto: API FastAPI que se desplegará en la nube; no quiero secretos en el repositorio.
- config.py: dataclass Config(database_url, secret_key, entorno, debug) y cargar_config() que lee os.environ; si falta DATABASE_URL o SECRET_KEY lanza RuntimeError con un mensaje que diga cuáles faltan; ENTORNO solo puede ser dev, test o prod (por defecto dev); DEBUG se convierte a booleano (por defecto False).
- app.py: carga la configuración al importar (falla rápido) y expone GET /api/config -> {"entorno","debug"}; nunca devuelvas SECRET_KEY ni DATABASE_URL.
- .env.example con las variables y valores de ejemplo, no reales.
- .gitignore con .env.
Devuelve los cuatro archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> La regla es: el **código** va al repositorio y la **configuración** vive en el entorno. Así el mismo código corre en desarrollo y en producción sin cambios, y los secretos nunca quedan en Git.
>
> Decisiones:
> - **Fallar rápido**: si falta una variable obligatoria, prefiero que la app no arranque con un `RuntimeError` claro a que arranque y truene en la primera petición.
> - **Sin valores por defecto para secretos**: un `SECRET_KEY` por defecto terminaría usándose en producción sin que nadie se diera cuenta.
> - **`/api/config` solo expone lo no sensible** (`entorno`, `debug`).
> - **`.env.example`** documenta qué variables existen; **`.env`** está en `.gitignore`.
> - **`DEBUG` se interpreta** (`"1"`, `"true"`, `"yes"`) en lugar de tomar cualquier texto como verdadero.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ninguna comprobación. Hallazgos:
>
> 1. **El caso HTTP revisa que la respuesta no contenga `SECRET_KEY` ni el valor `clave-de-prueba`.** No basta con no devolver el campo: tampoco puede aparecer en un mensaje de error o en un `repr`.
> 2. **La prueba de "falla rápido" borra las variables y vuelve a importar `config`.** Por eso `cargar_config()` lee `os.environ` cada vez que se llama, y no una sola vez al importar el módulo.
>
> Lo que haría distinto: con más variables usaría `pydantic-settings`, que valida tipos y lee `.env` solo en desarrollo.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/d64970bae488ada1a92082851f7615b1ceee74f4
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion32/sesion32_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion32.html

---
**Firma digital:** `XxZoroxX10`
