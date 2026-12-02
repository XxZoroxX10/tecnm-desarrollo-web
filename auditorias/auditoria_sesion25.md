# Bitácora de la Sesión 25 — Consultas Complejas, Joins y Carga Ansiosa (Eager Loading)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu consulta ansiosa se verá así

> Llegué al resultado completo: 3/3 casos HTTP y 1/1 comprobación en verde. Los autores llegan con sus libros usando `selectinload`, en dos consultas en lugar de N+1.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. Los autores llegan con sus libros
✅ 02. Un autor concreto trae sus libros
✅ 03. El listado de libros sigue disponible
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!

✅ Se usa carga ansiosa
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] Los autores llegan con sus libros → HTTP 200
- [x] Un autor concreto trae sus libros → HTTP 200
- [x] El listado de libros sigue disponible → HTTP 200
- [x] Se usa carga ansiosa

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI + SQLAlchemy 2.0 (síncrono) sobre `biblioteca.db`; datos de ejemplo cargados al iniciar si la base está vacía |
| **Rol** | Desarrollador backend que optimiza consultas y elimina el problema N+1 |
| **Especificación** | `GET /api/autores` → 200 `{"autores": [{id, nombre, libros: [{id, titulo}]}]}` con `selectinload`; `GET /api/autores/{id}` → 200 o 404; `GET /api/libros` → 200 `{"libros": [...]}`; respuestas con esquemas Pydantic |
| **Output** | Solo `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend con FastAPI y SQLAlchemy 2.0.
Contexto: tengo autores y libros (relación uno a muchos). Al listar autores con sus libros, el ORM hace una consulta por cada autor (problema N+1).
- Modelos Autor(id, nombre, libros) y Libro(id, titulo, autor_id, autor) con relationship y back_populates; libros ordenados por id.
- Si la base está vacía, carga: autor 1 "Gabriel García Márquez" con "Cien años de soledad" y autor 2 "Julio Cortázar" con "Rayuela".
- GET /api/autores -> {"autores": [{id, nombre, libros: [{id, titulo}]}]} usando selectinload(Autor.libros).
- GET /api/autores/{id} -> 200 o 404; GET /api/libros -> {"libros": [...]}.
- Responde con esquemas Pydantic (from_attributes=True), no con objetos ORM.
- Agrega un contador de sentencias SQL con event.listens_for(engine, "before_cursor_execute") para poder comprobar cuántas consultas se hacen.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> El problema N+1 aparece cuando cargo N autores y luego, al tocar `autor.libros`, el ORM lanza una consulta extra por cada uno. Con `selectinload` son siempre dos: una para los autores y otra para **todos** sus libros con `WHERE autor_id IN (...)`.
>
> Decisiones:
> - **`selectinload` en lugar de `joinedload`**: para colecciones (uno a muchos) no repite las filas del autor por cada libro.
> - **Contador de consultas** con un evento del engine y un endpoint de diagnóstico: así no tengo que creerle al ORM, lo puedo medir.
> - **Datos de ejemplo solo si la base está vacía**, con `flush()` para que los ids salgan en orden (1 y 2), que es lo que espera el contrato.
> - **Esquemas Pydantic con `from_attributes=True`**: la respuesta tiene la forma exacta del contrato y no expongo el modelo ORM.
> - `order_by="Libro.id"` en la relación para que el orden de los libros sea estable.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Lo que comprobé al revisar:
>
> 1. **El N+1 no rompe ninguna prueba**: sin `selectinload` el JSON sale igual, solo que con más consultas. Por eso el verificador revisa el código (que exista carga ansiosa) además del resultado, y por eso agregué el contador: es la única forma de ver la diferencia.
> 2. **Serializar fuera de la sesión**: si devolviera el objeto ORM después de cerrar la sesión y la relación no estuviera cargada, fallaría con `DetachedInstanceError`. Con la carga ansiosa la relación ya viene llena.
>
> Lo que haría distinto: en el proyecto integrador revisaría con el contador los endpoints que listan reportes con su usuario o categoría.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/5f0c21d9fd6e5f723306980faca9e67368e08f07
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion25/sesion25_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion25.html

---
**Firma digital:** `XxZoroxX10`
