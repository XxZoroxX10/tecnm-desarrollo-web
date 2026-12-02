# Bitácora de la Sesión 30 — Hito 3: API Persistente con ORM, Migraciones y Blindaje OWASP

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu Hito 3 completo se verá así

> Llegué al resultado completo: 5/5 casos HTTP y 2/2 comprobaciones en verde. El Hito 3 integra persistencia con SQLAlchemy, búsqueda parametrizada resistente a inyección, CORS con lista blanca y un `/health`.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 5 casos · app.py
==============================================================================
✅ 01. Crear un libro persistente
✅ 02. Listar los libros persistidos
✅ 03. La búsqueda resiste inyección
✅ 04. CORS autoriza el origen permitido
✅ 05. El healthcheck responde
------------------------------------------------------------------------------
RESULTADO: 5/5 casos correctos. ¡Resultado logrado!

✅ Hay persistencia real
✅ CORS está configurado
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] Crear un libro persistente → HTTP 201
- [x] Listar los libros persistidos → HTTP 200
- [x] La búsqueda resiste inyección → HTTP 200
- [x] CORS autoriza el origen permitido → HTTP 200
- [x] El healthcheck responde → HTTP 200
- [x] Hay persistencia real
- [x] CORS está configurado

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI + SQLAlchemy 2.0 sobre `biblioteca.db` + `CORSMiddleware`; integra las sesiones 21–28 |
| **Rol** | Desarrollador backend que entrega el Hito 3: persistencia real con blindaje OWASP |
| **Especificación** | `POST /api/libros` → 201; `GET /api/libros` → 200 `{"libros": [...]}`; `GET /api/libros/buscar?titulo=` con consulta parametrizada (`contains(..., autoescape=True)`) → el payload `' OR '1'='1` devuelve `[]`; `GET /api/libros/{id}` → 200 o 404; CORS con lista blanca (`https://app.ejemplo.com`); `GET /health` → 200 `{"status":"ok"}` o 503 si la base no responde |
| **Output** | Solo `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend que entrega el Hito 3 (persistencia y seguridad).
Contexto: junto lo de las sesiones 21 a 28 en una sola API FastAPI + SQLAlchemy 2.0 + SQLite (biblioteca.db).
- Modelo Libro(id, titulo, anio); tablas creadas al importar; una sesión por petición con Depends.
- POST /api/libros {"titulo","anio"} (Pydantic, extra="forbid") -> 201 {id, titulo, anio}.
- GET /api/libros -> {"libros": [...]}; GET /api/libros/{id} -> 200 o 404.
- GET /api/libros/buscar?titulo= -> usa Libro.titulo.contains(texto, autoescape=True), nunca SQL armado a mano; declárala antes de /{id}.
- CORSMiddleware con allow_origins=["https://app.ejemplo.com"].
- GET /health -> ejecuta SELECT 1; 200 {"status":"ok"} o 503 {"status":"error"}.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> Este hito es la suma de lo anterior: el CRUD persistente de la sesión 22, la búsqueda segura de la 27 y el CORS de la 28, más un `/health`.
>
> Decisiones:
> - **`contains(..., autoescape=True)`**: el ORM genera `LIKE :param ESCAPE '/'` y escapa los comodines solo. Es la versión con ORM de lo que hice a mano en la sesión 27.
> - **`/health` con `SELECT 1`**: no basta con que el proceso responda; compruebo que la base contesta y, si no, respondo 503 para que un balanceador deje de mandar tráfico.
> - **Mismo orden de rutas** que en la sesión 27: `/buscar` antes de `/{id}`.
> - **Esquemas de entrada con `extra="forbid"`** y de salida con `from_attributes`, como en el Hito 2.
>
> **Relación con el proyecto integrador (Reporte Ciudadano):** el Hito 3 del proyecto pide lo mismo. Ahí la búsqueda sería sobre los reportes (por colonia o categoría) con `contains(..., autoescape=True)`, CORS con el origen del frontend leído de una variable de entorno y un `/health` que revise la base.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Lo que cuidé al integrar:
>
> 1. **La base se limpia antes de verificar** (`limpiar=['biblioteca.db']`), así que el primer libro siempre es el `id` 1. Si dependiera de datos de una corrida anterior, el caso 1 fallaría.
> 2. **El payload de inyección devuelve `[]` por dos razones**: va como parámetro y, además, ningún título contiene ese texto. Confirmé que la consulta que genera el ORM lleva el parámetro y no el texto pegado.
>
> Lo que haría distinto: en el proyecto separaría todo en capas (routers, servicios, repositorios), como en el Hito 2, en lugar de un solo archivo.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/bd7e3d374cd1c3bcd3f11bedb57ae9f56385b331
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion30/sesion30_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion30.html

---
**Firma digital:** `XxZoroxX10`
