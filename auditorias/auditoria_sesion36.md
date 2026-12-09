# Bitácora de la Sesión 36 — Arquitectura Single Page Application (SPA) Ligera

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 08/12/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu SPA se verá así

> Llegué al resultado completo: 2/2 comprobaciones en verde. `router.js` escucha `hashchange`, lee `location.hash` y pinta la lista (`#/libros`), el detalle (`#/libros/{id}`) o el 404 dentro de `#app` sin recargar el documento.

```text
✅ El ruteador escucha el hash y renderiza vistas
✅ La página contiene el contenedor y los enlaces
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!

#/libros     -> vista de lista de libros
#/libros/1   -> vista de detalle del libro 1
#/no-existe  -> vista 404
```

## 2. Criterios de aceptación

- [x] El ruteador escucha el hash y renderiza vistas
- [x] La página contiene el contenedor y los enlaces

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | SPA ligera en JavaScript vanilla; la API de la biblioteca expone GET /api/libros y GET /api/libros/{id} |
| **Rol** | Desarrollador frontend que implementa un ruteador por hash |
| **Especificación** | `index.html` con `<nav><a href="#/libros">`, `<div id="app">` y `router.js`; tabla de rutas con expresiones regulares (`#/libros`, `#/libros/(\d+)`); `renderRoute()` que elige la vista según `location.hash`; vistas que usan `fetch` y pintan con `textContent`; vista 404 para rutas desconocidas y para un id que la API no encuentra; listeners de `hashchange` y `DOMContentLoaded` |
| **Output** | `index.html` y `router.js` |

### Prompt que utilicé

```text
Rol: desarrollador frontend sin frameworks.
Contexto: SPA de una biblioteca con rutas por hash; la API ofrece GET /api/libros y GET /api/libros/{id}.
- index.html: <nav> con <a href="#/libros">, un <div id="app"> y <script src="router.js">.
- router.js:
  - Una tabla de rutas [{patron: RegExp, vista}] para #/libros y #/libros/{id}.
  - async function renderRoute(): lee location.hash (por defecto #/libros), busca la ruta y llama a su vista; si ninguna coincide, vista404().
  - vistaLista() y vistaDetalle(id) piden los datos con fetch, revisan respuesta.ok y pintan dentro de #app con textContent.
  - Un 404 de la API en el detalle también muestra la vista 404.
  - window.addEventListener("hashchange", renderRoute) y en DOMContentLoaded.
Devuelve los dos archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> El hash **no viaja al servidor**: el navegador lo entrega a JavaScript, por eso navegar entre `#/libros` y `#/libros/1` no recarga el documento.
>
> Decisiones:
> - **Tabla de rutas con expresiones regulares** en lugar de un `if` por ruta: agregar una vista es agregar una línea.
> - **`replaceChildren()`** para cambiar el contenido de `#app` de una sola vez.
> - **Datos de respaldo** (dos libros) si la página se abre sin la API; así se puede probar el ruteo aunque el servidor no esté levantado. Si la API sí responde con un error (por ejemplo 404), ese error se respeta.
> - El **404 de un id inexistente** se trata igual que una ruta desconocida: el usuario ve la misma vista.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ninguna comprobación. Hallazgos:
>
> 1. **`hashchange` solo se dispara cuando el hash cambia**, no al abrir la página; por eso también se escucha `DOMContentLoaded`, o la primera carga quedaría en blanco.
> 2. **El orden de las rutas importa**: `#/libros/1` no debe coincidir con el patrón de la lista; por eso cada expresión termina en `$`.
>
> Lo que haría distinto: para URLs sin `#` usaría la History API (`pushState`), pero el servidor tendría que devolver `index.html` en cualquier ruta.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/42eaf35073e1bbcdfe43e51710922e6ea944a565
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion36/sesion36_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion36.html

---
**Firma digital:** `XxZoroxX10`
