# Bitácora de la Sesión 37 — Pruebas Automatizadas E2E con Postman / Newman CLI

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 08/12/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu suite E2E se verá así

> Llegué al resultado completo: 3/3 comprobaciones en verde. La colección (esquema Postman v2.1) tiene 6 peticiones en orden: registro, login (guarda `{{token}}` con `pm.environment.set`), crear libro, listar, perfil y perfil sin token; cada una valida el código HTTP y el JSON.

```text
✅ La colección tiene aserciones y variables
✅ El entorno define la URL base
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
✅ La colección tiene al menos cinco peticiones
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] La colección tiene aserciones y variables
- [x] El entorno define la URL base
- [x] La colección tiene al menos cinco peticiones

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Colección Postman v2.1 ejecutable con Newman (`npx newman run coleccion.json -e entorno.json`) contra la API de la biblioteca en http://127.0.0.1:8000 |
| **Rol** | Ingeniero de QA que automatiza una prueba E2E encadenada |
| **Especificación** | Peticiones en orden: POST /api/registro (201), POST /api/token (200, guarda `token`), POST /api/libros con `Bearer {{token}}` (201, guarda `libro_id`), GET /api/libros (200, incluye `libro_id`), GET /api/perfil (200, mismo usuario), GET /api/perfil sin token (401). Cada petición con `pm.response.to.have.status` y aserciones sobre el JSON; entorno con `base_url`, `usuario`, `password`, `token` y `libro_id` |
| **Output** | `coleccion.json` y `entorno.json` |

### Prompt que utilicé

```text
Rol: ingeniero de QA.
Contexto: API FastAPI de una biblioteca con /api/registro, /api/token, /api/libros y /api/perfil (Bearer).
Crea una colección Postman (schema v2.1) y un entorno para Newman:
- coleccion.json con, en este orden: registro (201), login (200 + pm.environment.set("token", ...)), crear libro con Authorization: Bearer {{token}} (201 + guardar libro_id), listar libros (200 y que incluya libro_id), perfil (200 y mismo usuario) y perfil sin token (401).
- Cada petición: pm.test con pm.response.to.have.status(...) y al menos una aserción sobre el JSON.
- entorno.json con base_url=http://127.0.0.1:8000, usuario, password, token y libro_id.
Devuelve los dos archivos JSON.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> En Postman **el orden de los elementos es el orden de ejecución**, así que el login va antes de cualquier ruta protegida y deja el token listo para las demás.
>
> Decisiones:
> - **Variables de entorno** para todo lo que cambia (`base_url`, usuario, token, `libro_id`): la misma colección sirve en local, en Docker o en la nube.
> - **Aserciones sobre el JSON**, no solo sobre el código: el registro no debe devolver `password`, la lista debe incluir el libro recién creado y el perfil debe ser del usuario del token.
> - Agregué una **sexta petición sin token** (401) que no pedía el contrato: una suite E2E también debe probar que lo protegido sigue protegido.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ninguna comprobación. Hallazgos:
>
> 1. **El registro solo da 201 la primera vez**: si se repite la corrida con el mismo usuario, la API responde 409. En el proyecto integrador lo resolví con un sufijo único por corrida (`pm.collectionVariables`).
> 2. **El verificador valida la estructura**, no ejecuta Newman; para la salida real hay que correr `npx newman run` con el servidor levantado.
>
> Lo que haría distinto: correría la colección en CI (GitHub Actions) contra el contenedor Docker en cada push.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/65344157829b65d87695907872ad429b04a93d1f
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion37/sesion37_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion37.html

---
**Firma digital:** `XxZoroxX10`
