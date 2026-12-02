# Bitácora de la Sesión 24 — Migraciones de Base de Datos con Alembic / Phinx

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu migración se verá así

> Llegué al resultado completo: 3/3 comprobaciones de archivos y 1/1 de la migración en verde. El modelo, la configuración de Alembic y la migración 0001 (que crea y revierte la tabla `libros`) quedaron listos.

```text
✅ El modelo Libro existe
✅ Alembic está configurado
✅ Env.py conoce los metadatos
------------------------------------------------------------------------------
RESULTADO: 3/3 comprobaciones correctas. ¡Resultado logrado!

✅ La migración crea y revierte la tabla libros
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] El modelo Libro existe
- [x] Alembic está configurado
- [x] Env.py conoce los metadatos
- [x] La migración crea y revierte la tabla libros

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | SQLAlchemy 2.0 + Alembic sobre `sqlite:///biblioteca.db`; la URL puede sobrescribirse con la variable `DATABASE_URL` |
| **Rol** | Desarrollador backend que versiona el esquema de la base de datos |
| **Especificación** | `modelos.py` con `Base` y `Libro(id, titulo VARCHAR(80), anio)`; `alembic.ini` con `script_location` y `sqlalchemy.url`; `migrations/env.py` con `target_metadata = Base.metadata` y modos offline/online; migración `0001` cuyo `upgrade()` crea `libros` y cuyo `downgrade()` la elimina |
| **Output** | Cuatro archivos: `modelos.py`, `alembic.ini`, `migrations/env.py` y `migrations/versions/0001_crear_libros.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend que versiona el esquema con Alembic.
Contexto: tengo un modelo Libro con SQLAlchemy 2.0 y SQLite (biblioteca.db). Hasta ahora creaba las tablas con create_all, pero quiero poder cambiar el esquema sin borrar datos.
- modelos.py: Base (DeclarativeBase) y Libro(id PK, titulo String(80) no nulo, anio entero no nulo).
- alembic.ini: script_location = migrations y sqlalchemy.url = sqlite:///biblioteca.db.
- migrations/env.py: target_metadata = Base.metadata; si existe DATABASE_URL, que sustituya la URL del .ini; modo offline y online; render_as_batch=True porque es SQLite.
- migrations/versions/0001_crear_libros.py: revision "0001", down_revision None; upgrade() crea la tabla libros con las mismas columnas del modelo y downgrade() la elimina.
Devuelve los cuatro archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> La idea central es que el esquema también se versiona, igual que el código. `create_all` solo crea lo que falta; nunca altera una tabla que ya existe. Con Alembic cada cambio queda en una migración con `upgrade()` y `downgrade()`.
>
> Decisiones:
> - **`target_metadata = Base.metadata`** en `env.py`: así `alembic revision --autogenerate` puede comparar mis modelos con la base y proponer la migración.
> - **La URL desde `DATABASE_URL`**: en el `.ini` dejé SQLite para desarrollo, pero en producción se toma de la variable de entorno y no queda escrita en el repositorio.
> - **`render_as_batch=True`**: SQLite no soporta todos los `ALTER TABLE`; en modo batch Alembic recrea la tabla cuando hace falta.
> - **`downgrade()` hace exactamente lo contrario de `upgrade()`**: si una migración sale mal, puedo regresar al estado anterior.
> - Las columnas de la migración son las mismas del modelo (`String(80)`, `nullable=False`) para que modelo y base no se desincronicen.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ninguna comprobación. Lo que sí entendí al revisar el verificador:
>
> 1. **La migración se probó con un `op` simulado.** El verificador carga mi archivo, le inyecta un objeto falso que registra las llamadas y comprueba que `upgrade()` llama a `create_table("libros")` y `downgrade()` a `drop_table("libros")`. No se aplicó contra una base real dentro del cuaderno.
> 2. Para verlo de verdad en mi equipo tendría que correr `alembic upgrade head` (crea la tabla) y después `alembic downgrade base` (la borra), y revisar `alembic_version`. Lo anoto como pendiente para no afirmar algo que no ejecuté.
>
> Lo que haría distinto: en el proyecto integrador dejaría de usar `create_all` al arrancar y generaría la primera migración con `--autogenerate`, revisándola a mano antes de aplicarla.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/df97b65bf729297ed6938c32f190891432ca39a7
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion24/sesion24_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion24.html

---
**Firma digital:** `XxZoroxX10`
