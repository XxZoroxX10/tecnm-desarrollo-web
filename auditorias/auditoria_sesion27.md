# Bitácora de la Sesión 27 — Blindaje OWASP: Prevención Total de SQL Injection (SQLi)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu búsqueda segura se verá así

> Llegué al resultado completo: 3/3 casos HTTP y 1/1 comprobación en verde. La búsqueda usa `LIKE ?` con parámetros y el payload `' OR '1'='1` devuelve una lista vacía en lugar de toda la tabla.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. Una búsqueda normal encuentra un libro
✅ 02. El payload de inyección no devuelve toda la tabla
✅ 03. El acceso por id sigue funcionando
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!

✅ La consulta usa parámetros
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] Una búsqueda normal encuentra un libro → HTTP 200
- [x] El payload de inyección no devuelve toda la tabla → HTTP 200
- [x] El acceso por id sigue funcionando → HTTP 200
- [x] La consulta usa parámetros

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI + `sqlite3` sobre `biblioteca.db` con tres libros de ejemplo |
| **Rol** | Desarrollador backend que blinda las consultas contra SQL Injection (OWASP A03) |
| **Especificación** | `GET /api/libros/buscar?titulo=` → 200 `{"libros": [...]}` con `LIKE ?` parametrizado y comodines escapados; el payload `' OR '1'='1` devuelve `{"libros": []}`; `GET /api/libros/{id}` → 200 o 404; `titulo` de 1 a 100 caracteres; nunca f-strings en SQL |
| **Output** | Solo `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend que cuida la seguridad (OWASP A03: Inyección).
Contexto: FastAPI con sqlite3 y una tabla libros(id, titulo). Tengo una búsqueda que armaba el SQL con f-string y es vulnerable.
- Al iniciar crea la tabla y, si está vacía, inserta 3 libros (el 1 es "Cien años de soledad").
- GET /api/libros/buscar?titulo= (Query de 1 a 100 caracteres) -> {"libros": [{id, titulo}]} con
  "SELECT id, titulo FROM libros WHERE titulo LIKE ? ESCAPE '\\'" y el valor como parámetro.
- Escapa %, _ y \ del texto del usuario para que no funcionen como comodines.
- GET /api/libros/{id} -> 200 o 404, también con parámetro.
- Declara /buscar ANTES de /{id}.
- Nunca concatenes ni uses f-strings para construir SQL.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> Con un parámetro `?`, el texto del usuario viaja **como dato**, no como parte del SQL. Por eso `' OR '1'='1` se busca literalmente como un título y no encuentra nada, en lugar de convertir la condición en verdadera para todas las filas.
>
> Decisiones:
> - **`LIKE ? ESCAPE '\'`** y una función `escapar_like()` que antepone `\` a `%`, `_` y `\`: el parámetro evita la inyección, pero no evita que alguien mande `%` y reciba toda la tabla. Son dos problemas distintos.
> - **Longitud máxima de 100** en el `Query`: no evita la inyección, pero limita búsquedas abusivas.
> - **`closing()` y `with con`** para cerrar la conexión y confirmar o deshacer siempre.
> - **`/buscar` declarado antes de `/{libro_id}`**: FastAPI evalúa las rutas en orden.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso, pero hubo dos hallazgos:
>
> 1. **El orden de las rutas.** Si `/api/libros/{libro_id}` estuviera antes, la petición a `/api/libros/buscar` caería en esa ruta e intentaría convertir "buscar" en entero, con un 422. Lo dejé documentado en el código.
> 2. **Los comodines de `LIKE`.** El parámetro no resuelve todo: un `%` en el título también devolvería la tabla completa. Por eso agregué el escape; no es inyección, pero sí es una fuga de datos.
>
> Lo que haría distinto: en el proyecto usaría el ORM (`contains(..., autoescape=True)`), que hace lo mismo sin escribir el SQL a mano; así lo hice en la sesión 30.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/f4666f3689e44c6fc14f9dd1bcc9c20855d635ee
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion27/sesion27_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion27.html

---
**Firma digital:** `XxZoroxX10`
