# Bitácora de la Sesión 35 — Renderizado Dinámico del DOM y Estado del Cliente

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 08/12/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu interfaz reactiva se verá así

> Llegué al resultado completo: 2/2 comprobaciones en verde. El estado (`estado.libros`) es la fuente de verdad; `render()` reconstruye la lista y los botones Eliminar cambian el estado y vuelven a pintar sin recargar la página.

```text
✅ Hay estado, render y eventos
✅ La página carga el renderizador
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!

DOM que produce render() antes de eliminar:
<ul id="lista">
  <li data-id="1">Rayuela <button>Eliminar</button></li>
  <li data-id="2">Cien años de soledad <button>Eliminar</button></li>
</ul>
DOM después de eliminar el id 1 (sin recargar):
<ul id="lista">
  <li data-id="2">Cien años de soledad <button>Eliminar</button></li>
</ul>
```

## 2. Criterios de aceptación

- [x] Hay estado, render y eventos
- [x] La página carga el renderizador

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Página estática con JavaScript moderno sin frameworks; mismo patrón que usará la SPA del proyecto integrador |
| **Rol** | Desarrollador frontend que separa estado, render y eventos |
| **Especificación** | `index.html` con `<ul id="lista">` y `app.js`; objeto `estado` con los libros; `render()` que vacía y reconstruye la lista con `createElement`/`appendChild`; botón Eliminar por libro con `data-id`; `addEventListener` (delegación en la lista) que actualiza el estado y llama a `render()`; formulario con `preventDefault()` para agregar libros sin recargar |
| **Output** | `index.html` y `app.js` |

### Prompt que utilicé

```text
Rol: desarrollador frontend sin frameworks.
Contexto: una lista de libros que debe cambiar sin recargar la página.
- index.html: un formulario para agregar un título, un <p id="contador"> y un <ul id="lista">, con <script src="app.js"> al final del body.
- app.js:
  - const estado = { libros: [...], siguienteId }  -> única fuente de verdad.
  - function render(): vacía #lista y crea un <li data-id> por libro con textContent y un botón "Eliminar".
  - eliminarLibro(id) y agregarLibro(titulo) solo cambian el estado y llaman a render().
  - Un solo addEventListener("click") en la lista (delegación) para los botones Eliminar.
  - El submit del formulario usa preventDefault() para no recargar.
Devuelve los dos archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> La regla del día: **el estado manda y el DOM obedece**. Si borro un `<li>` a mano pero no lo quito del arreglo, el siguiente `render()` lo revive.
>
> Decisiones:
> - **Delegación de eventos:** un solo `addEventListener` en `#lista` en lugar de uno por botón. Sirve también para los `<li>` que se crean después, porque `render()` los reemplaza todos.
> - **`textContent` y `createElement`** en lugar de concatenar HTML: un título con `<script>` se muestra como texto.
> - **`data-id`** en cada `<li>` para saber qué libro eliminar sin depender de la posición.
> - Agregué un **formulario y un contador** que no pedía el contrato, para comprobar que agregar y eliminar pasan por el mismo `render()`.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ninguna comprobación. Hallazgos:
>
> 1. **El verificador revisa el código, no lo ejecuta.** Para ver el antes/después real hay que abrir la página y revisar la pestaña *Elements* de las herramientas de desarrollo.
> 2. **El `submit` recarga la página** si no se llama a `preventDefault()`: el estado se perdería y la lista volvería a los dos libros iniciales.
>
> Lo que haría distinto: en listas grandes no reconstruiría todo en cada cambio; actualizaría solo el elemento afectado (o usaría una librería con DOM virtual).

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/cfe7aa16ec3b7d08faf7ff7df2a043f7b4f37b02
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion35/sesion35_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion35.html

---
**Firma digital:** `XxZoroxX10`
