# Sistema de Control de Asistencia en los Laboratorios — Universidad de Ibagué

**Equipo:** Jhon Edwin Olivera Duarte · Juan Andrés Bejarano Garzón · Sebastián Rodríguez
**Repositorio:** https://github.com/JhonOlivera/Control-asistencia-Labs

**Otras páginas de esta Wiki:** [Diagrama de clases](Diagrama-de-clases) · [Diagrama de secuencia](Diagrama-de-secuencia) · [Diagrama Entidad-Relación](Diagrama-Entidad-Relación) · [Diagrama de user flow](Diagrama-de-user-flow) · [Mock-ups](Mock-ups) · [Gestión de Riesgos](Gestion-de-Riesgos)

---

## 1. Contexto del Trabajo

Actualmente, el registro de asistencia a las prácticas de laboratorio de la Universidad de Ibagué se hace de forma manual, con listas físicas o planillas de Excel que se diligencian al inicio de cada sesión. Esto genera pérdida de tiempo, errores de digitación, extravío de formatos y dificultad para consultar el historial de un estudiante o para obtener estadísticas por curso.

El proyecto **Sistema de Control de Asistencia en los Laboratorios** pone el foco en **el laboratorio**: quien controla el espacio (el encargado del laboratorio, con rol de Administrador) abre una sesión, el sistema envía a cada estudiante del curso un **enlace único por correo** y el estudiante registra su asistencia con **un solo clic, sin iniciar sesión ni llenar formularios**.

**¿A quién impacta?**
- **Encargado del laboratorio (Administrador):** deja de pasar lista y puede ver en vivo quién marcó asistencia.
- **Estudiantes:** marcan su asistencia fácilmente y quedan con un registro confiable.
- **Docentes:** consultan reportes y estadísticas de asistencia de sus cursos.
- **Coordinación académica:** recibe alertas y resúmenes de los estudiantes en riesgo.

**Cómo funciona el sistema**
- Solo **Administradores y Docentes inician sesión**, con su cuenta de Google. El **estudiante no tiene cuenta**: el enlace del correo es su credencial.
- El administrador crea una sesión (curso, laboratorio, fecha y hora) y envía los enlaces. Cada enlace tiene un token **de un solo uso, con vencimiento**.
- Al abrir el enlace, el sistema registra la asistencia como **PRESENTE** o **TARDE** (según la hora de la sesión) y muestra la confirmación.
- El administrador monitorea la sesión en vivo y la cierra; quienes no marcaron quedan como **AUSENTE**.
- Un dashboard muestra el promedio de asistencia y los estudiantes por debajo del 80 %.

---

## 2. Historias de Usuario

**HU01 — Registrar asistencia mediante enlace**
> Como **administrador (encargado del laboratorio)**, quiero **que cada estudiante registre su propia asistencia con un clic desde un enlace enviado a su correo** para **llevar un control confiable sin listas físicas ni formularios**.

*Criterios de aceptación:*
- Cada estudiante activo del curso recibe un enlace con un token único.
- El estudiante registra su asistencia sin iniciar sesión.
- La asistencia se marca como PRESENTE, o TARDE si se registra después de la tolerancia (15 minutos) desde la hora de la sesión; se guarda la hora exacta.
- El enlace es de un solo uso y vence; si ya se usó, venció o la sesión está cerrada, el sistema lo rechaza con un mensaje claro.
- No se permite registrar dos veces al mismo estudiante en la misma sesión.

**HU02 — Consultar historial de asistencia**
> Como **administrador o docente**, quiero **consultar el historial de asistencia de un estudiante** para **verificar que sus registros sean correctos**.

*Criterios de aceptación:*
- Se listan las sesiones del estudiante, con fecha, curso, laboratorio y estado en cada una.
- Se muestra el porcentaje de asistencia acumulado por curso.

**HU03 — Crear sesión de laboratorio y enviar los enlaces**
> Como **administrador (encargado del laboratorio)**, quiero **crear una sesión de laboratorio con curso, laboratorio, fecha y hora, y enviar los enlaces de asistencia** para **que los estudiantes puedan registrarse**.

*Criterios de aceptación:*
- El sistema exige curso, laboratorio, fecha y hora antes de guardar la sesión.
- El laboratorio debe estar activo y la sesión debe caer dentro de su horario disponible.
- No se permite crear dos sesiones abiertas con el mismo laboratorio, fecha y hora.
- Los estudiantes activos del curso no pueden superar la capacidad del laboratorio.
- El administrador puede monitorear la sesión en vivo y cerrarla; al cerrar, quienes no marcaron quedan como AUSENTE.

**HU04 — Consultar estadísticas de asistencia**
> Como **docente o administrador**, quiero **ver un dashboard con las estadísticas de asistencia** para **identificar estudiantes con baja asistencia**.

*Criterios de aceptación:*
- Se muestran las sesiones realizadas, el promedio de asistencia y el total de estudiantes.
- Se lista a los estudiantes por debajo del 80 %, con su porcentaje y sesiones asistidas sobre totales.
- *(Siguiente entrega)* Filtros por curso, docente y fechas, y exportación a PDF o Excel.

**HU05 — Gestionar estudiantes**
> Como **administrador del sistema**, quiero **registrar, editar, inactivar e inscribir estudiantes en cursos** para **mantener actualizada la base de datos académica**.

*Criterios de aceptación:*
- El código de estudiante y el correo deben ser únicos.
- No se puede eliminar un estudiante con registros de asistencia asociados (solo inactivar).

**HU06 — Recibir alerta de riesgo por baja asistencia**
> Como **estudiante**, quiero **recibir un aviso por correo cuando mi porcentaje de asistencia se acerque al umbral mínimo (75 %)** para **reaccionar antes de perder la materia por faltas**.

*Criterios de aceptación:*
- El sistema calcula el porcentaje después de cada sesión cerrada.
- Si cae por debajo del 80 %, se envía un correo al estudiante.
- El aviso indica cuántas faltas más puede permitirse.

**HU07 — Justificar una inasistencia**
> Como **estudiante**, quiero **adjuntar un soporte (incapacidad, excusa académica) a una sesión donde falté** para **que mi ausencia no cuente en contra de mi porcentaje si es aprobada**.

*Criterios de aceptación:*
- El estudiante sube un archivo (PDF o imagen) asociado a una sesión, dentro de un plazo máximo (por ejemplo, 3 días hábiles), desde un enlace seguro enviado a su correo.
- La justificación queda "pendiente" hasta que se apruebe o rechace.
- Si se aprueba, la asistencia pasa de AUSENTE a JUSTIFICADO y no cuenta en contra del porcentaje.

**HU08 — Corregir un registro de asistencia**
> Como **administrador (encargado del laboratorio)**, quiero **editar el estado de asistencia de un estudiante después de cerrada la sesión** para **corregir errores sin anular toda la sesión**.

*Criterios de aceptación:*
- La edición solo es posible dentro de una ventana de tiempo definida (por ejemplo, 48 horas).
- Todo cambio queda en un historial de auditoría (quién, cuándo, de qué estado a cuál).

**HU09 — Configurar laboratorios y horarios disponibles**
> Como **administrador del sistema**, quiero **registrar los laboratorios con su capacidad y horarios disponibles** para **evitar agendar sesiones en espacios ocupados o inexistentes**.

*Criterios de aceptación:*
- No se puede crear una sesión fuera del horario de disponibilidad del laboratorio.
- Un laboratorio puede ponerse "en mantenimiento" para bloquear su uso, y volver a activarse.
- El número de estudiantes del curso no puede superar la capacidad del laboratorio.

**HU10 — Recibir alertas automáticas de estudiantes en riesgo**
> Como **coordinador académico**, quiero **recibir por correo un resumen automático (semanal o mensual) de los estudiantes por debajo del umbral de asistencia** para **intervenir a tiempo sin generar el reporte manualmente**.

*Criterios de aceptación:*
- El sistema envía el resumen sin que el coordinador lo solicite.
- El resumen incluye estudiante, curso, docente y porcentaje actual.
- Se puede configurar la frecuencia del envío y el umbral.

### Estado de las historias de usuario

| HU | Estado | Observación |
|---|---|---|
| HU01 | ✅ Implementada | Envío por correo, token de un solo uso, confirmación |
| HU02 | 🟡 En curso | Endpoint listo; pantalla de historial en desarrollo |
| HU03 | ✅ Implementada | Crear sesión, enviar enlaces, monitoreo en vivo y cierre |
| HU04 | 🟡 Parcial | Dashboard y estudiantes en riesgo; filtros y exportación pendientes |
| HU05 | 🟡 En curso | CRUD de estudiantes en desarrollo |
| HU06 | ⏳ Siguiente entrega | |
| HU07 | ⏳ Siguiente entrega | Entidad modelada |
| HU08 | ⏳ Siguiente entrega | Entidad de auditoría modelada |
| HU09 | ✅ Implementada | CRUD de laboratorios, pantalla y validación de capacidad |
| HU10 | ⏳ Siguiente entrega | |

---

## 3. Requerimientos No Funcionales

Clasificados por atributo de calidad (ISO/IEC 25010):

| # | Requerimiento no funcional | Atributo de calidad | Prioridad |
|---|---|---|---|
| RNF01 | El sistema debe responder a consultas de asistencia en menos de 2 segundos | Eficiencia / Rendimiento | Alta |
| RNF02 | Los datos de asistencia no deben perderse ante fallos del sistema (respaldo periódico) | Fiabilidad | Alta |
| RNF03 | Solo los usuarios autenticados con Google y registrados como Administrador o Docente pueden acceder al panel | Seguridad | Alta |
| RNF04 | La interfaz debe ser comprensible para un encargado de laboratorio sin conocimientos técnicos | Usabilidad | Media |
| RNF05 | El sistema debe soportar el crecimiento en estudiantes y laboratorios sin degradar el rendimiento | Escalabilidad | Media |
| RNF06 | El código debe estar modularizado por capas (controlador, servicio, repositorio) para facilitar el mantenimiento | Mantenibilidad | Media |
| RNF07 | El sistema debe ser compatible con navegadores modernos (Chrome, Firefox, Edge) | Portabilidad | Baja |
| RNF08 | Toda edición a un registro de asistencia ya guardado debe quedar auditada (usuario, fecha, valor anterior y nuevo) | Trazabilidad / Seguridad | Alta |
| RNF09 | Los enlaces de asistencia deben ser de un solo uso, con vencimiento, y rechazarse si la sesión está cerrada | Seguridad | Alta |

---

## 4. Diseño

### 4.1 User Flow
Recorrido de los dos tipos de usuario: el estudiante que registra su asistencia con el enlace del correo (sin iniciar sesión) y el administrador o docente que ingresa con Google. Ver la página [Diagrama de user flow](Diagrama-de-user-flow).

### 4.2 Mock-ups
Mock-up navegable del Avance 1 (versión inicial), diseños de referencia y capturas del prototipo actual. Ver la página [Mock-ups](Mock-ups).
Mock-up navegable en línea: https://jhonolivera.github.io/Control-asistencia-Labs/mockup/

### 4.3 Diagramas
- [Diagrama de clases](Diagrama-de-clases)
- [Diagrama de secuencia](Diagrama-de-secuencia): creación de la sesión, envío de enlaces y registro de asistencia, con el caso de token inválido.
- [Diagrama Entidad-Relación](Diagrama-Entidad-Relación)

### 4.4 Herramientas y tecnologías

| Herramienta / Tecnología | Uso | Justificación |
|---|---|---|
| Java + Spring Boot | Backend | Robusto para aplicaciones web académicas y ya dominado por el equipo |
| Angular | Frontend | Framework estructurado, coherente con la arquitectura por capas del backend |
| MySQL en la nube (Aiven) | Base de datos | Cumple la restricción de no usar base de datos local |
| Login con Google (OAuth 2.0 + JWT) | Autenticación | Cumple la restricción de autenticación sin manejar contraseñas |
| Gmail SMTP / API de correo | Envío de enlaces | Entrega de los enlaces de asistencia |
| Git / GitHub (Projects, Wiki) | Control de versiones y seguimiento | Trabajo colaborativo por ramas y Pull Requests |
| Vercel y Render | Despliegue (planeado) | Frontend estático y backend en contenedor |

---

## 5. Interacción con Stakeholders

Durante el desarrollo se socializaron los requerimientos con el profesor (cliente del proyecto) y con el equipo, y se registraron los siguientes ajustes:

| Observación | Ajuste |
|---|---|
| Se debe distinguir entre llegada tarde y ausencia total | Se agregó el estado "tarde" en las HU y en el modelo de datos |
| Debe quedar registrada la hora exacta de la asistencia | Se agregó el campo `horaRegistro` en la entidad Asistencia |
| Si hay una incapacidad médica, no debería contar como falta | Se agregó HU07 (justificación de inasistencias) |
| Quiero enterarme antes de quedar en riesgo de perder la materia | Se agregó HU06 (alerta temprana) |
| **Profesor:** el foco del sistema debe ser el laboratorio, no el docente | Se reorientó el contexto y las HU01, HU03 y HU08 al rol de Administrador (encargado del laboratorio) |
| **Profesor:** que el estudiante reciba un enlace por correo y con un clic quede registrada su asistencia, sin llenar nada | Se implementó el registro por enlace con token de un solo uso (HU01, RNF09) |

---

## 6. Corrección de pendientes del Avance 1

| Observación del profesor | Corrección |
|---|---|
| Faltó el diagrama entidad-relación | Elaborado: [Diagrama Entidad-Relación](Diagrama-Entidad-Relación) |
| El diagrama de secuencia no era un diagrama de secuencia | Rehecho con líneas de vida, barras de activación y fragmento `alt`: [Diagrama de secuencia](Diagrama-de-secuencia) |
| Los mock-ups no se entregaron | Publicados en la página [Mock-ups](Mock-ups), junto con una versión navegable |
| Falla en el entendimiento del problema: el foco debe ser el laboratorio | Contexto y historias de usuario reescritos con el Administrador como actor principal |
| Las HU se desvían por no tener bien el problema | HU01, HU03 y HU08 reescritas; diagramas de clases y user flow actualizados |
| En la sustentación se leyó todo y no se respondieron las preguntas | Cada integrante presenta la parte que implementó y debe poder explicarla |

---

## 7. Calidad

- **Gestión de la configuración del software (GCS):** documento en PDF entregado por separado.
- **Gestión de riesgos:** ver la página [Gestión de Riesgos](Gestion-de-Riesgos).
- **Seguimiento de tareas:** tablero de GitHub Projects con las historias de usuario y su estado.