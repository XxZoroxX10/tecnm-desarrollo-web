# Bitácora de la Sesión 28 — Blindaje Web: Cross-Origin Resource Sharing (CORS)

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu CORS se verá así

> Llegué al resultado completo: 3/3 casos HTTP y 1/1 comprobación en verde. Solo `https://app.ejemplo.com` recibe `access-control-allow-origin`, el preflight autoriza POST y un origen desconocido no recibe permiso.

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. El origen autorizado recibe permiso
✅ 02. El preflight autoriza el método
✅ 03. Un origen desconocido no recibe permiso
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!

✅ Se usa el middleware CORS
------------------------------------------------------------------------------
RESULTADO: 1/1 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] El origen autorizado recibe permiso → HTTP 200
- [x] El preflight autoriza el método → HTTP 200
- [x] Un origen desconocido no recibe permiso → HTTP 200
- [x] Se usa el middleware CORS

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI con `CORSMiddleware` de Starlette; la API la consume un frontend en `https://app.ejemplo.com` |
| **Rol** | Desarrollador backend que configura CORS de forma restrictiva |
| **Especificación** | Lista blanca con un solo origen; métodos `GET, POST, OPTIONS`; encabezados `Content-Type, Authorization`; el origen permitido recibe `access-control-allow-origin` con su valor exacto (nunca `*`); el preflight `OPTIONS` autoriza POST; un origen desconocido no recibe el encabezado; `GET /api/libros` → `{"libros": []}` |
| **Output** | Solo `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend que configura la seguridad del navegador.
Contexto: API FastAPI que consume un frontend publicado en https://app.ejemplo.com.
- Agrega CORSMiddleware con allow_origins=["https://app.ejemplo.com"] (lista blanca, nunca "*").
- allow_methods=["GET","POST","OPTIONS"], allow_headers=["Content-Type","Authorization"], allow_credentials=False.
- El origen permitido debe recibir access-control-allow-origin con su valor exacto; un preflight OPTIONS con Access-Control-Request-Method: POST debe responder 200 y autorizar POST; un origen desconocido no debe recibir el encabezado.
- GET /api/libros -> {"libros": []}.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> CORS no protege al servidor: es el **navegador** el que decide si deja que un script de otro origen lea la respuesta. El servidor solo declara a quién se lo permite.
>
> Decisiones:
> - **Lista blanca explícita** en lugar de `*`: con `*` cualquier página podría leer las respuestas desde el navegador de un usuario.
> - **Métodos y encabezados mínimos**: solo los que usa el frontend. `Authorization` hace falta para el token.
> - **`allow_credentials=False`**: no uso cookies entre orígenes; si algún día las uso, `*` ni siquiera estaría permitido.
> - Un origen desconocido recibe la respuesta 200 pero **sin** el encabezado: el navegador la bloquea. No hace falta responder 403.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Lo que entendí al revisar las pruebas:
>
> 1. **El caso 3 responde 200**, y al principio me pareció raro. La protección no está en el código de estado, sino en que falta `access-control-allow-origin`; sin él el navegador no entrega la respuesta al script.
> 2. **CORS no reemplaza la autenticación.** Con `curl` o Postman se puede llamar a la API desde cualquier lado; CORS solo aplica en navegadores. Por eso las rutas sensibles siguen necesitando token.
>
> Lo que haría distinto: leería los orígenes de una variable de entorno, como hice después en la sesión 40, para no cambiar el código al pasar a producción.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/6a1d5aacfe4ee8790bd3d2da9f1911c82684372f
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion28/sesion28_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion28.html

---
**Firma digital:** `XxZoroxX10`
