# Bitácora de la Sesión 31 — Contenedorización Básica con Docker y Dockerfiles

**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pedro Pablo Pool Ché  
**Matrícula:** 23531067  
**Track:** Python/FastAPI  
**Fecha:** 18/11/2026

---

## 1. Resultado al que llegué

**Resultado esperado:** Tu imagen se construirá y ejecutará así

> Llegué al resultado completo: 4/4 comprobaciones en verde. El `Dockerfile` usa `python:3.12-slim`, instala dependencias antes de copiar el código, corre como `appuser` y arranca con uvicorn; `.dockerignore` deja fuera `.git`, `__pycache__` y `.env`.

```text
✅ Dockerfile reproducible y sin secretos
✅ Usuario sin privilegios y arranque con uvicorn
✅ Contexto de construcción limpio
✅ Dependencias declaradas
------------------------------------------------------------------------------
RESULTADO: 4/4 comprobaciones correctas. ¡Resultado logrado!
```

## 2. Criterios de aceptación

- [x] Dockerfile reproducible y sin secretos
- [x] Usuario sin privilegios y arranque con uvicorn
- [x] Contexto de construcción limpio
- [x] Dependencias declaradas

## 3. Mi contrato C-R-E-O

| Elemento | Definición |
| :--- | :--- |
| **Contexto** | Docker; imagen base `python:3.12-slim`; la API FastAPI vive en `app.py` y escucha en el puerto 8000 |
| **Rol** | Ingeniero que empaqueta la API de forma reproducible y segura |
| **Especificación** | `Dockerfile` con `WORKDIR /app`, `COPY requirements.txt` antes que el código (caché de capas), `pip install --no-cache-dir`, usuario `appuser` creado con `useradd` y activado con `USER`, `CMD` con uvicorn en `0.0.0.0:8000`, sin secretos ni `--reload`; `.dockerignore` que excluye `.git`, `__pycache__`, `.env` y bases locales; `requirements.txt` con fastapi y uvicorn |
| **Output** | `requirements.txt`, `Dockerfile` y `.dockerignore` |

### Prompt que utilicé

```text
Rol: ingeniero que contenedoriza una API.
Contexto: API FastAPI en app.py (objeto app), puerto 8000.
- requirements.txt con fastapi, uvicorn[standard], pydantic y sqlalchemy con versiones mínimas.
- Dockerfile: FROM python:3.12-slim; WORKDIR /app; COPY requirements.txt y RUN pip install --no-cache-dir antes de COPY . . para aprovechar la caché de capas; crea el usuario appuser con useradd y cambia a USER appuser; EXPOSE 8000; CMD ["uvicorn","app:app","--host","0.0.0.0","--port","8000"].
- Nada de secretos en la imagen (ni ENV SECRET ni COPY .env), nada de --reload, nada de USER root.
- .dockerignore: .git, __pycache__, .env, *.db, .venv.
Devuelve los tres archivos.
```

## 4. Decisiones de diseño

- ¿Qué estructura elegiste y por qué?
- ¿Qué validaste en el borde de la API y qué dejaste a la lógica de negocio?
- ¿Qué cambiarías si mañana otro equipo consumiera tu API?

> Una imagen es reproducible si con el mismo `Dockerfile` y el mismo `requirements.txt` sale lo mismo en cualquier máquina.
>
> Decisiones:
> - **`python:3.12-slim`**: mucho más ligera que la imagen completa y con lo necesario para FastAPI.
> - **Copiar `requirements.txt` primero**: si solo cambia el código, Docker reutiliza la capa de dependencias y la construcción tarda segundos.
> - **`--no-cache-dir`**: la caché de pip no sirve dentro de la imagen y solo la hace más pesada.
> - **Usuario `appuser`**: si alguien explota la app, no es root dentro del contenedor.
> - **`.dockerignore`**: evita meter `.env` (secretos), `.git` y bases de datos locales en el contexto.
> - **`0.0.0.0`** en el `CMD`: dentro del contenedor, `127.0.0.1` no sería accesible desde fuera.

## 5. Errores, hallazgos y correcciones

- ¿Qué caso de la verificación falló primero?
- ¿Qué aprendiste al corregirlo?
- ¿Qué harías distinto la próxima vez?

> No falló ninguna comprobación. Hallazgos:
>
> 1. **No construí la imagen en el cuaderno.** Colab no tiene Docker; el verificador revisa el contenido de los archivos. Para probarlo en mi equipo correría `docker build -t biblioteca .` y `docker run -p 8000:8000 biblioteca`.
> 2. **El verificador prohíbe textos como `COPY .env` o `USER root`** buscando en el archivo, así que también cuentan los comentarios. Cuidé no escribir esas cadenas ni como ejemplo.
>
> Lo que haría distinto: para el proyecto agregaría un `HEALTHCHECK` que llame a `/health` y pasaría `DATABASE_URL` y `SECRET_KEY` con `docker run -e` o un `env_file`, nunca dentro de la imagen.

## 6. Evidencia

- **Commit:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/commit/860139deb52e25b371fd8d25daa4641aeb59e9ee
- **Cuaderno ejecutado:** https://github.com/XxZoroxX10/tecnm-desarrollo-web/blob/main/laboratorios/sesion31/sesion31_laboratorio.ipynb
- **Presentación:** https://ijmarquezl.github.io/tecnm-desarrollo-web/presentaciones/sesion31.html

---
**Firma digital:** `XxZoroxX10`
