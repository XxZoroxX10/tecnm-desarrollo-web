# Bitácora de la Sesión 34 — Integración Frontend: Fetch API y JavaScript Asíncrono

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu cliente se verá así en el navegador

> Llegué al resultado completo: 2/2 comprobaciones en verde. El cliente usa `fetch` con `async/await`, valida `respuesta.ok`, envía JSON con `JSON.stringify` y hace la petición autenticada con `Authorization: Bearer`.

```text
✅ El cliente usa fetch, valida la respuesta y autentica
✅ La página carga el cliente
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] El cliente usa fetch, valida la respuesta y autentica
- [x] La página carga el cliente

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Página HTML estática servida junto a la API FastAPI (`/api/libros`, `/api/perfil`); JavaScript moderno sin frameworks |
| **Rol** | Desarrollador frontend que consume una API REST con Fetch |
| **Especificación** | `index.html` con `<ul id="lista">` y `app.js`; `app.js` con funciones `async`, `fetch`, validación de `respuesta.ok` (fetch no falla con 404/500), `await respuesta.json()`, render con `textContent`, POST con `JSON.stringify` y `Content-Type`, y petición autenticada con `Authorization: Bearer` |
| **Output** | `index.html` y `app.js` |

### Prompt que utilicé

```text
Rol: desarrollador frontend sin frameworks.
Contexto: una API FastAPI expone GET/POST /api/libros y GET /api/perfil (requiere token). La página se sirve desde el mismo origen.
- index.html: un formulario (título y año), un <ul id="lista"> y <script src="app.js"> al final del <body>.
- app.js:
  - async function pedir(url, opciones): hace fetch, revisa respuesta.ok y si no lanza un Error con el estado; si es 204 no lee cuerpo; si no, devuelve await respuesta.json().
  - cargarLibros(): GET /api/libros y dibuja cada libro en #lista con textContent (no innerHTML).
  - crearLibro(): POST con method, headers {"Content-Type":"application/json"} y body JSON.stringify(...).
  - cargarPerfil(): lee el token de sessionStorage y hace GET /api/perfil con Authorization: `Bearer ${token}`.
  - Muestra los errores en pantalla.
Devuelve los dos archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> Lo más importante de `fetch` es que **no lanza error con un 404 o un 500**: la promesa solo se rechaza si falla la red. Por eso toda llamada pasa por `pedir()`, que revisa `respuesta.ok`.
>
> Decisiones:
> - **Una sola función `pedir()`** para centralizar el manejo de errores y el `json()`.
> - **`textContent` en lugar de `innerHTML`** al pintar títulos: si un título trae `<script>`, se muestra como texto y no se ejecuta (evito XSS).
> - **`Content-Type: application/json`** en el POST; sin él FastAPI no interpreta el cuerpo como JSON y responde 422.
> - **`Authorization: Bearer`** para la ruta protegida, igual que en las sesiones 17 y 18.
> - El `<script>` va al final del `<body>` para que el DOM ya exista cuando corre.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ninguna comprobación. Hallazgos:
>
> 1. **El verificador revisa el código, no lo ejecuta en un navegador.** Para probarlo de verdad abriría la página servida por la API y vería la pestaña *Network* de las herramientas de desarrollo.
> 2. **El 204 no tiene cuerpo.** Si hiciera `respuesta.json()` en un DELETE, fallaría con "Unexpected end of JSON input"; por eso `pedir()` lo revisa antes.
>
> Lo que haría distinto: en una app con datos sensibles no guardaría el token en `localStorage`, por el riesgo de XSS; lo mantendría en memoria o en `sessionStorage` (como hice en la sesión 40), o usaría cookie `HttpOnly` con protección CSRF (sesión 29).

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/1422e69d295c1696562ea5f81f54157e82221b10
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion34/sesion34_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion34.html

---
**Firma digital:** `XxZoroxX10`
