# Bitácora de la Sesión 26 — Transacciones ACID, Aislamiento y Rollback

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu préstamo transaccional se verá así

> Llegué al resultado completo: 5/5 casos HTTP y 1/1 comprobación en verde. El préstamo descuenta el stock y registra el préstamo en la misma transacción; el segundo intento responde 409 y el stock nunca queda negativo.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 5 casos · app.py
==============================================================================
✅ 01. El libro inicia con un ejemplar
✅ 02. El primer préstamo se completa
✅ 03. El stock quedó en cero
✅ 04. El segundo préstamo falla con 409
✅ 05. El stock no quedó negativo
------------------------------------------------------------------------------
RESULTADO: 5/5 casos correctos. ¡Resultado logrado!

✅ La operación usa una transacción
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] El libro inicia con un ejemplar → HTTP 200
- [x] El primer préstamo se completa → HTTP 201
- [x] El stock quedó en cero → HTTP 200
- [x] El segundo préstamo falla con 409 → HTTP 409
- [x] El stock no quedó negativo → HTTP 200
- [x] La operación usa una transacción

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI + SQLAlchemy 2.0 sobre `biblioteca.db`; el libro 1 inicia con 1 ejemplar |
| **Rol** | Desarrollador backend que garantiza atomicidad (ACID) en una operación de dos pasos |
| **Especificación** | `GET /api/libros/{id}` → 200 `{id, titulo, ejemplares}` o 404; `POST /api/prestamos {"libro_id","usuario"}` → 201 `{prestamo_id, libro_id, quedan}`; sin stock → 409 `{"error":"sin ejemplares"}` sin cambiar nada; descuento atómico `UPDATE ... WHERE ejemplares > 0` y `commit`/`rollback` explícitos |
| **Output** | Solo `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend que cuida la integridad de los datos.
Contexto: biblioteca con FastAPI y SQLAlchemy 2.0. Prestar un libro son dos pasos: restar un ejemplar y registrar el préstamo. Si uno falla, no debe quedar el otro a medias.
- Modelos Libro(id, titulo, ejemplares) y Prestamo(id, libro_id FK, usuario). Al iniciar, si no existe, crea el libro 1 "Rayuela" con 1 ejemplar.
- GET /api/libros/{id} -> {id, titulo, ejemplares} o 404.
- POST /api/prestamos {"libro_id","usuario"} (Pydantic, extra="forbid"):
  1) UPDATE libros SET ejemplares = ejemplares - 1 WHERE id = ? AND ejemplares > 0 (atómico, sin leer antes);
  2) si no afectó filas: rollback y 404 si el libro no existe o 409 {"error":"sin ejemplares"};
  3) si afectó: inserta el préstamo en la misma transacción, commit y responde 201 {prestamo_id, libro_id, quedan}.
- Ante cualquier excepción, rollback.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> La atomicidad es "todo o nada": restar el stock y crear el préstamo se confirman juntos con un solo `commit`, o se deshacen juntos con `rollback`.
>
> Decisiones:
> - **`UPDATE ... WHERE ejemplares > 0` en lugar de leer y luego restar**: si dos personas piden el último ejemplar al mismo tiempo, las dos leerían 1 y las dos restarían. Con la condición dentro del `UPDATE`, es la base la que decide y solo una petición afecta la fila.
> - **`rowcount == 0`** me dice que no había stock (o que el libro no existe); en ese caso hago `rollback` y distingo 404 de 409.
> - **`flush()` antes del `commit`** para obtener el `id` del préstamo sin confirmar todavía.
> - **409 Conflict** porque la petición es válida pero choca con el estado actual del recurso.
> - El `except Exception` hace `rollback` y vuelve a lanzar el error: nunca dejo una transacción abierta.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Lo que cuidé:
>
> 1. **El 409 no debía alterar nada.** Por eso el caso 5 vuelve a consultar el libro: el stock sigue en 0, no en -1. Eso solo se cumple porque la resta es condicional.
> 2. **`HTTPException` dentro del `try`.** Un `except Exception` genérico también atraparía el 404 y lo convertiría en 500. Por eso puse un `except HTTPException: raise` antes del genérico.
>
> Lo que haría distinto: con PostgreSQL probaría la concurrencia de verdad con varias peticiones en paralelo; con SQLite y `TestClient` las peticiones van una por una.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/6fb4dd8b18c73717c22a83043737b42206ea6691
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion26/sesion26_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion26.html

---
**Firma digital:** `XxZoroxX10`
