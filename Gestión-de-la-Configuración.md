# Gestión de la Configuración del Software (GCS / SCM)
 
Cómo el equipo identifica, versiona, cambia y entrega los elementos del **Sistema de Control de Asistencia en los Laboratorios**. Aplica al repositorio de código, a la Wiki y al despliegue. Ver también la página de [[Arquitectura]].

Stack: Spring Boot 4.1 / Java 25 (backend), Angular 22 (frontend), MySQL 8.4 (Aiven).
 
## 1. Elementos de configuración
 
| Elemento | Ubicación | Cómo se controla |
|---|---|---|
| Código del backend (Spring Boot) | `backend/` en el repositorio | Git, ramas y Pull Requests |
| Código del frontend (Angular) | `frontend/` en el repositorio | Git, ramas y Pull Requests |
| Dockerfile y configuración de despliegue | `backend/Dockerfile`, `frontend/vercel.json` | Git, ramas y Pull Requests |
| Documentación técnica y mock-up | `docs/`, `README.md`, `CLAUDE.md` | Git, ramas y Pull Requests |
| Documentación del proyecto | Wiki de GitHub (historial de ediciones) | Historial de la Wiki |
| Configuración sensible (base de datos, correo, Google OAuth, JWT) | Variables de entorno en cada plataforma (IntelliJ en local, Render, Vercel) | **No se versiona**; solo se documentan los nombres de las variables |
| Tareas e historias de usuario | Issues y tablero de GitHub Projects | Estados del tablero (Backlog, En progreso, Hecho) |
 
## 2. Control de versiones y flujo de ramas
 
Se usa **GitHub Flow**:
 
1. La rama `main` siempre contiene código estable y es la que se despliega.
2. Cada tarea se desarrolla en una rama propia creada desde `main`, con nombre descriptivo: `feature/hu05-estudiantes-backend`, `feature/ui-tokens`, `fix/...`.
3. Los cambios llegan a `main` **solo por Pull Request**; no se hace push directo.
4. La rama `main` está protegida: exige Pull Request y al menos **1 aprobación** de otro integrante.
5. El merge se hace con **merge commit** (no squash), para conservar la autoría de cada commit.
6. Cada integrante hace sus commits con su propia cuenta de GitHub.
## 3. Convención de commits
 
Se usa **Conventional Commits**, en español:
 
```
tipo(ámbito): descripción corta
 
feat(estudiantes): agregar API de gestión de estudiantes (HU05)
fix(login): corregir redirección después del inicio de sesión
docs(wiki): agregar página de Gestión de Riesgos
```
 
Tipos usados: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
 
## 4. Gestión de cambios
 
Todo cambio sigue el mismo ciclo:
 
1. **Issue / historia de usuario** en el tablero (HUxx) con criterios de aceptación.
2. **Rama** desde `main`.
3. **Desarrollo y pruebas**: pruebas unitarias en los servicios y verificación manual de la pantalla.
4. **Pull Request** con descripción de los cambios y `Closes #N` para cerrar el issue.
5. **Revisión**: otro integrante revisa y aprueba.
6. **Merge a `main`** y despliegue.
7. **Verificación** en el entorno desplegado.
## 5. Líneas base y versiones
 
- Cada entrega (avance) se congela en una **línea base**: después del último merge no se modifica el repositorio.
- Las versiones se identifican con **tags** de Git. La línea base del Avance 2 se etiqueta como `v2.0.0` sobre el último commit de `main`.
- Los cambios posteriores a una línea base entran por el mismo flujo (rama, PR, revisión).
## 6. Gestión de entornos y secretos
 
| Entorno | Backend | Frontend | Base de datos |
|---|---|---|---|
| Local | IntelliJ (`localhost:8080`) | `npm start` (`localhost:4200`) | MySQL local |
| Producción | Render (contenedor Docker) | Vercel | MySQL en Aiven |
 
- Ninguna credencial se guarda en el repositorio: el código solo lee variables de entorno (`DB_HOST`, `DB_PASSWORD`, `MAIL_PASSWORD`, `GOOGLE_CLIENT_SECRET`, `JWT_SECRET`, `FRONTEND_URL`, `BREVO_API_KEY`, `BREVO_SENDER_EMAIL`, `BREVO_SENDER_NAME`, `TZ` (America/Bogota), entre otras).
- `.gitignore` excluye archivos de entorno y artefactos de compilación.
- La URL del frontend permitida en CORS y en el redireccionamiento del login se configura por variable (`FRONTEND_URL`), sin cambiar el código entre entornos.
## 7. Entrega y despliegue
 
- **Frontend:** Vercel despliega automáticamente cada vez que se hace merge a `main`.
- **Backend:** Render construye la imagen desde el `Dockerfile` del repositorio y se redespliega desde `main`.
- Después de cada despliegue se verifica que el frontend cargue y que el backend responda (una petición sin token debe devolver 401).
## 8. Auditoría y trazabilidad
 
- El historial de Git (autor, fecha, mensaje) y los Pull Requests permiten rastrear quién cambió qué y por qué.
- Cada Pull Request enlaza con su issue o historia de usuario.
- La Wiki conserva el historial de ediciones de cada página.
- Las revisiones cruzadas de Pull Request dejan evidencia de que los cambios fueron revisados antes de llegar a `main`.