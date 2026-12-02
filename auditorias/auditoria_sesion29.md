# Bitácora de la Sesión 29 — Protección Anti-CSRF y Cookies HttpOnly / SameSite

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu protección CSRF se verá así

> Llegué al resultado completo: 4/4 casos HTTP en verde. El login emite una cookie `HttpOnly` y `SameSite=Lax`, y el logout solo funciona si llega el token CSRF correcto en `X-CSRF-Token` (403 sin él, 204 con él).

```text
==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El login emite una cookie HttpOnly y SameSite
✅ 02. El logout sin token se rechaza
✅ 03. El token CSRF se obtiene
✅ 04. El logout con token funciona
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] El login emite una cookie HttpOnly y SameSite → HTTP 200
- [x] El logout sin token se rechaza → HTTP 403
- [x] El token CSRF se obtiene → HTTP 200
- [x] El logout con token funciona → HTTP 204

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | FastAPI con sesiones en memoria identificadas por cookie; usuario de prueba `ana/secreta` |
| **Rol** | Desarrollador backend que protege acciones con cookie contra CSRF |
| **Especificación** | `POST /api/login` → 200 y cookie `session` con `HttpOnly` y `SameSite=Lax`; `GET /api/csrf` → 200 `{"csrf_token"}` ligado a la sesión; `POST /api/logout` sin `X-CSRF-Token` o con uno incorrecto → 403; con el token correcto → 204 y la sesión se borra en el servidor; sin sesión → 401; comparación con `hmac.compare_digest` |
| **Output** | Solo `app.py` |

### Prompt que utilicé

```text
Rol: desarrollador backend que protege una aplicación con sesión por cookie.
Contexto: FastAPI con sesiones en memoria (diccionario). Usuario de prueba ana / secreta.
- POST /api/login {"usuario","password"} -> 200 y Set-Cookie "session" con un id aleatorio (secrets.token_urlsafe), httponly=True, samesite="lax", secure=False solo para pruebas en http.
- GET /api/csrf -> {"csrf_token"} generado con secrets y guardado en la sesión actual; 401 si no hay sesión.
- POST /api/logout: exige el encabezado X-CSRF-Token igual al de la sesión (hmac.compare_digest); sin él o incorrecto -> 403; correcto -> borra la sesión en el servidor, borra la cookie y responde 204.
- Compara la contraseña también con compare_digest.
Devuelve solo app.py.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> El ataque CSRF funciona porque el navegador manda la cookie **solo**, aunque la petición la origine otra página. El token sincronizador lo evita: la acción exige además un valor que solo mi frontend puede leer y que va en un encabezado, no en la cookie.
>
> Decisiones:
> - **`HttpOnly`**: JavaScript no puede leer la cookie de sesión, así que un XSS no la roba directamente.
> - **`SameSite=Lax`**: el navegador no manda la cookie en peticiones POST que vienen de otros sitios; es una primera barrera.
> - **Token CSRF ligado a la sesión** y enviado en `X-CSRF-Token`: aunque la cookie viaje, sin el token la acción se rechaza con 403.
> - **`hmac.compare_digest`** para comparar en tiempo constante.
> - El logout **borra la sesión en el servidor**, no solo la cookie del navegador.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ningún caso. Hallazgos al revisar:
>
> 1. **`secure=False`.** Lo dejé así porque las pruebas corren en `http`; con `True` el cliente solo devolvería la cookie por HTTPS y el logout no encontraría la sesión. En producción con HTTPS va en `True`; lo dejé comentado en el código.
> 2. **El verificador conserva las cookies entre casos**, igual que un navegador. Por eso el caso 3 obtiene el token de la sesión creada en el caso 1 sin que yo mande la cookie a mano.
>
> Lo que haría distinto: en una API con JWT en el encabezado `Authorization` (como el proyecto integrador) CSRF no aplica de la misma forma, porque el navegador no manda ese encabezado solo; es un riesgo propio de las cookies.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/66821cd663a8f54781c7b1a37da98aaf0c4e3916
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion29/sesion29_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion29.html

---
**Firma digital:** `XxZoroxX10`
