# Bitácora de la Sesión 40 — Hito 4: Demostración API Full-Stack en Producción con SPA

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 08/12/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu demostración final se verá así

> Llegué al resultado completo en Colab: 9/9 casos HTTP y 2/2 comprobaciones del cliente en verde. La API integra SQLite (SQLAlchemy), JWT con roles (`ana` user y `admin`), 403 para el panel de admin, CORS con lista blanca y `/health` con la base; la SPA (`index.html` + `app.js`) consume la API con `fetch` y el token Bearer.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 9 casos · app.py
==============================================================================
✅ 01. El sistema está sano
✅ 02. Se crea un libro persistente
✅ 03. El libro se lista
✅ 04. El usuario se autentica
✅ 05. El usuario consulta su perfil
✅ 06. El usuario no entra al panel admin
✅ 07. El administrador sí entra
✅ 08. El administrador consulta el panel
✅ 09. CORS autoriza al cliente
------------------------------------------------------------------------------
RESULTADO: 9/9 casos correctos. ¡Resultado logrado!
✅ Cliente SPA presente
✅ El cliente consume la API
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] El sistema está sano → HTTP 200
- [x] Se crea un libro persistente → HTTP 201
- [x] El libro se lista → HTTP 200
- [x] El usuario se autentica → HTTP 200
- [x] El usuario consulta su perfil → HTTP 200
- [x] El usuario no entra al panel admin → HTTP 403
- [x] El administrador sí entra → HTTP 200
- [x] El administrador consulta el panel → HTTP 200
- [x] CORS autoriza al cliente → HTTP 200
- [x] Cliente SPA presente
- [x] El cliente consume la API

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI + SQLAlchemy 2 (SQLite) + bcrypt + PyJWT en Google Colab (Python 3.13); cliente en HTML y JavaScript vanilla servido por la misma API |
| **Rol** | Desarrollador full-stack que integra todo el semestre en una demo |
| **Especificación** | GET /health → 200 con base; POST /api/libros → 201 con id; GET /api/libros → 200 `{"libros":[...]}`; POST /api/token (JSON) → 200 con `access_token`; GET /api/perfil con Bearer → 200; GET /api/admin/panel → 403 para `ana` y 200 para `admin`; DELETE /api/libros/{id} solo admin; preflight OPTIONS desde `https://app.ejemplo.com` → 200 con `Access-Control-Allow-Origin`; `index.html` con `id="lista"` y `app.js` con `fetch`, `await respuesta.json()` y `Authorization` |
| **Output** | `app.py`, `index.html` y `app.js` |

### Prompt que utilicé

```text
Rol: desarrollador full-stack.
Contexto: demo final del semestre; FastAPI + SQLAlchemy (SQLite biblioteca.db) + bcrypt + PyJWT, y un cliente SPA servido por la misma app.
- app.py:
  - Tablas Usuario y Libro creadas al importar; usuarios de prueba ana/secreta (user) y admin/admin123 (admin) con hash bcrypt.
  - GET /health con SELECT 1 (503 si falla). POST /api/libros (201) y GET /api/libros ({"libros": [...]}).
  - POST /api/token con JSON {usuario, password} -> {access_token, token_type}; 401 genérico si falla.
  - GET /api/perfil (Bearer) sin exponer el hash; GET /api/admin/panel: 401 sin token, 403 si no es admin, 200 si es admin.
  - CORSMiddleware con lista blanca https://app.ejemplo.com.
  - GET / devuelve index.html y GET /app.js el script.
- index.html con formulario de login, formulario de libro y <ul id="lista">.
- app.js con una función pedir() que usa fetch, agrega Authorization: Bearer, revisa respuesta.ok y hace await respuesta.json(); pinta con textContent.
Devuelve los tres archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> La demo integra lo de todo el semestre: contrato HTTP, capas, bcrypt + JWT, roles, SQLite, CORS, salud y un cliente que consume la API.
>
> Decisiones:
> - **Tablas y usuarios se crean al importar el módulo**: el verificador (y una demo en vivo) no ejecuta eventos de arranque, así que la app debe estar lista en cuanto se importa.
> - **401 vs 403**: sin token o con token alterado → 401 con `WWW-Authenticate: Bearer`; token válido sin rol admin → 403.
> - **El cliente se sirve desde la misma app** (`/` y `/app.js`): mismo origen, sin depender de CORS. CORS queda con lista blanca para un cliente externo (`https://app.ejemplo.com`).
> - **Token en `sessionStorage`** y todo pintado con `textContent`, igual que en la SPA del proyecto integrador.
> - Agregué `DELETE /api/libros/{id}` solo para admin, que no pedía el contrato, para que el rol tenga efecto sobre los datos y no solo sobre el panel.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Hallazgos:
>
> 1. **Crear libros no requiere token** porque así lo define el contrato (caso 02 sin `Authorization`). En el proyecto integrador sí se exige token para crear.
> 2. **`biblioteca.db` debe empezar vacía** para que el libro tenga `id: 1`; el verificador la borra antes de importar (`limpiar`).
> 3. **bcrypt es lento a propósito**: hashear dos usuarios al importar añade cerca de un segundo; usé `rounds=10` para la demo.
>
> Lo que haría distinto: mover la creación de tablas a Alembic (como en el proyecto) y no sembrar usuarios con contraseñas fijas fuera de una demo.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/c8027f62fd41b145b52696868d055d66a32d9d64
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion40/sesion40_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion40.html

---
**Firma digital:** `XxZoroxX10`
