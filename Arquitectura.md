# Arquitectura final

El frontend en **Angular** (desplegado en Vercel) habla con una API REST en **Spring Boot** (desplegada en Render), que es la única que accede a la base de datos **MySQL** en Aiven. **Google OAuth2** gestiona el inicio de sesión de administradores y docentes, y **Brevo** envía los correos con el enlace único de asistencia.

```mermaid
flowchart LR
    U[Administrador y estudiantes] --> F[Frontend Angular 22 - Vercel]
    F --> A[API REST Spring Boot 4.1 - Render]
    A --> D[(MySQL 8.4 - Aiven)]
    G[Google OAuth2] --> A
    A --> B[Brevo - envío de correos]
```

## Componentes

| Componente | Tecnología | Dónde se despliega | Para qué sirve |
|---|---|---|---|
| Frontend | Angular 22 | Vercel | Interfaz web para administradores, docentes y la confirmación pública de asistencia |
| API REST | Spring Boot 4.1 / Java 25 | Render (Docker) | Lógica de negocio: sesiones, estudiantes, laboratorios, asistencia y reportes |
| Base de datos | MySQL 8.4 | Aiven | Almacena cursos, estudiantes, laboratorios, sesiones y registros de asistencia |
| Autenticación | Google OAuth2 + JWT | Google / API | Inicio de sesión de administradores y docentes |
| Correos | Brevo (API) y SMTP de Gmail (respaldo local) | Brevo / local | Envío del enlace único de asistencia a los estudiantes |

## Flujo de una sesión

1. **Configurar:** se registran el laboratorio (capacidad, horario) y los cursos con sus estudiantes activos.
2. **Abrir sesión:** el administrador abre una sesión de laboratorio (curso, fecha y hora) dentro del horario disponible.
3. **Enviar enlaces:** el sistema genera un token único por estudiante activo y envía el correo con el enlace mediante Brevo.
4. **Confirmar asistencia:** el estudiante hace clic en su enlace, sin iniciar sesión, y el sistema registra presente o tarde.
5. **Cerrar sesión:** el administrador cierra la sesión de laboratorio.
6. **Consultar:** el administrador o docente consulta el historial y el dashboard de asistencia.

## Decisiones y limitaciones

- **Brevo por API** en lugar de SMTP: el puerto SMTP está restringido en el hosting gratuito de producción; Gmail SMTP se mantiene solo como respaldo para el entorno local.
- **Zona horaria fija** `America/Bogota` mediante la variable de entorno `TZ`, para que la hora de registro no dependa de la zona horaria del servidor.
- El servidor gratuito de **Render** se duerme tras ~15 minutos de inactividad y tarda cerca de 90 segundos en responder al despertar.
- El plan gratuito de **MySQL en Aiven** se retira el **21 de diciembre de 2026**; antes de esa fecha hay que migrar a otro plan o proveedor.

---

[Volver al Home](Home)
