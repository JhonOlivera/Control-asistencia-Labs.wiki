# Avance 1 de Proyecto — Documentación
## Sistema de Control de Asistencia en los Laboratorios — Universidad de Ibagué

---

## 1. Contexto del Trabajo

Actualmente, el registro de asistencia a las prácticas de laboratorio en la Universidad de Ibagué se realiza de manera manual, mediante listas físicas o planillas de Excel que el docente o el auxiliar de laboratorio diligencian al inicio de cada sesión. Este proceso genera pérdida de tiempo, errores de digitación, extravío de formatos y dificultad para consultar el historial de asistencia de un estudiante o generar reportes por curso o periodo académico.

El proyecto **Sistema de Control de Asistencia en los Laboratorios** busca resolver esta problemática mediante una aplicación que permita registrar y consultar la asistencia de forma digital, rápida y confiable.

**¿A quién impacta?**
- **Docentes y auxiliares de laboratorio:** quienes actualmente pasan la lista manualmente.
- **Estudiantes:** quienes necesitan claridad y respaldo sobre su asistencia.
- **Coordinación académica:** quien requiere reportes consolidados de asistencia.

**Funcionalidades relevantes que tendrá el sistema:**
- Registro de estudiantes, docentes y laboratorios.
- Registro de sesiones de laboratorio (fecha, hora, curso, docente).
- Toma de asistencia por sesión (presente, ausente, tarde), mediante escaneo del QR del carné estudiantil desde la vista del docente.
- Consulta de historial de asistencia por estudiante o curso.
- Justificación de inasistencias por parte del estudiante, con aprobación docente.
- Alertas automáticas por bajo porcentaje de asistencia, tanto para el estudiante como para coordinación.
- Generación de reportes de asistencia.

---

## 2. Historias de Usuario

**HU01 — Registrar asistencia**
> Como **docente de laboratorio**, quiero **registrar la asistencia de los estudiantes al inicio de la sesión** para **llevar un control confiable sin depender de listas físicas**.

*Criterios de aceptación:*
- Dado que el docente inició una sesión de laboratorio, cuando selecciona un estudiante de la lista del curso, entonces puede marcarlo como presente, ausente o tarde.
- El sistema debe guardar la hora exacta del registro.
- No se debe permitir registrar asistencia dos veces para el mismo estudiante en la misma sesión.

**HU02 — Consultar historial de asistencia**
> Como **estudiante**, quiero **consultar mi historial de asistencia a los laboratorios** para **verificar que mis registros sean correctos**.

*Criterios de aceptación:*
- El estudiante puede ver la lista de sesiones a las que fue citado, con su estado de asistencia en cada una.
- El sistema muestra el porcentaje de asistencia acumulado en el curso.

**HU03 — Registrar una nueva sesión de laboratorio**
> Como **docente**, quiero **crear una nueva sesión de laboratorio con fecha, hora y curso asociado** para **poder tomar asistencia en ella**.

*Criterios de aceptación:*
- El sistema exige fecha, hora, laboratorio y curso antes de guardar la sesión.
- No se permite crear dos sesiones con el mismo laboratorio, fecha y hora simultáneamente.

**HU04 — Generar reporte de asistencia**
> Como **coordinador académico**, quiero **generar un reporte de asistencia por curso y periodo** para **identificar estudiantes con baja asistencia**.

*Criterios de aceptación:*
- El reporte permite filtrar por curso, docente y rango de fechas.
- El reporte puede exportarse (por ejemplo, en PDF o Excel).

**HU05 — Gestionar estudiantes**
> Como **administrador del sistema**, quiero **registrar, editar o eliminar estudiantes** para **mantener actualizada la base de datos académica**.

*Criterios de aceptación:*
- El sistema valida que el código de estudiante sea único.
- No se puede eliminar un estudiante con registros de asistencia asociados (solo inactivar).

**HU06 — Recibir alerta de riesgo por baja asistencia**
> Como **estudiante**, quiero **recibir una notificación cuando mi porcentaje de asistencia se acerque al umbral mínimo (75%)** para **poder reaccionar antes de perder la materia por faltas**.

*Criterios de aceptación:*
- El sistema calcula el porcentaje automáticamente después de cada sesión registrada.
- Si el porcentaje cae por debajo del 80% (umbral de alerta temprana), se genera una notificación visible al estudiante (correo o dentro de la plataforma).
- La notificación indica cuántas faltas más el estudiante puede permitirse antes de quedar en riesgo de reprobar por inasistencia.

**HU07 — Justificar una inasistencia**
> Como **estudiante**, quiero **adjuntar un soporte (incapacidad médica, excusa académica) a una sesión donde falté** para **que mi ausencia no cuente en contra de mi porcentaje si es aprobada**.

*Criterios de aceptación:*
- El estudiante puede subir un archivo (PDF/imagen) asociado a una sesión específica dentro de un plazo máximo (ej. 3 días hábiles).
- La justificación queda en estado "pendiente" hasta que el docente o coordinación la apruebe o rechace.
- Si se aprueba, el estado de esa sesión cambia de "ausente" a "justificado" y no afecta el cálculo de asistencia mínima.

**HU08 — Corregir un registro de asistencia erróneo**
> Como **docente**, quiero **poder editar el estado de asistencia de un estudiante después de cerrada la sesión** para **corregir errores de digitación sin tener que anular toda la sesión**.

*Criterios de aceptación:*
- La edición solo es posible dentro de una ventana de tiempo definida (ej. 48 horas después de cerrada la sesión).
- Todo cambio queda registrado en un historial de auditoría (quién cambió, cuándo, de qué estado a qué estado).
- El estudiante puede ver que su registro fue modificado (transparencia).

**HU09 — Configurar laboratorios y horarios disponibles**
> Como **administrador del sistema**, quiero **registrar los laboratorios existentes con su capacidad y horarios disponibles** para **evitar que se agenden sesiones en espacios ya ocupados o inexistentes**.

*Criterios de aceptación:*
- El sistema valida que no se cree una sesión en un laboratorio fuera de su horario de disponibilidad.
- Se puede marcar un laboratorio como "en mantenimiento" para bloquear temporalmente su uso.
- El número de estudiantes citados no puede superar la capacidad registrada del laboratorio.

**HU10 — Recibir alertas automáticas de estudiantes en riesgo**
> Como **coordinador académico**, quiero **recibir un resumen automático (semanal o mensual) de estudiantes por debajo del umbral de asistencia** para **intervenir a tiempo sin tener que generar el reporte manualmente cada vez**.

*Criterios de aceptación:*
- El sistema envía el resumen sin que el coordinador tenga que solicitarlo cada vez.
- El resumen incluye estudiante, curso, docente y porcentaje actual.
- Se puede configurar la frecuencia del envío (semanal/mensual) y el umbral que dispara la inclusión en el resumen.

---

## 3. Requerimientos No Funcionales

Clasificados por atributo de calidad (ISO/IEC 25010) y ordenados por prioridad:

| # | Requerimiento no funcional | Atributo de calidad | Prioridad |
|---|------------------------------|----------------------|-----------|
| RNF01 | El sistema debe responder a consultas de asistencia en menos de 2 segundos | Eficiencia / Rendimiento | Alta |
| RNF02 | Los datos de asistencia no deben perderse ante fallos del sistema (respaldo periódico) | Fiabilidad | Alta |
| RNF03 | Solo usuarios autenticados (docentes, administradores) pueden registrar asistencia | Seguridad | Alta |
| RNF04 | La interfaz debe ser comprensible para un docente sin conocimientos técnicos, sin necesidad de capacitación extensa | Usabilidad | Media |
| RNF05 | El sistema debe poder soportar el crecimiento en número de estudiantes y laboratorios sin degradar el rendimiento | Escalabilidad | Media |
| RNF06 | El código debe estar modularizado para facilitar el mantenimiento y la incorporación de nuevas funcionalidades | Mantenibilidad | Media |
| RNF07 | El sistema debe ser compatible con navegadores modernos (Chrome, Firefox, Edge) | Portabilidad | Baja |
| RNF08 | Toda edición a un registro de asistencia ya guardado debe quedar auditada (usuario, fecha, valor anterior y nuevo) | Trazabilidad / Seguridad | Alta |

---

## 4. Diseño

### 4.1 User Flow
Recorrido principal del docente al tomar asistencia:

```
Inicio de sesión → Selección de curso/laboratorio → 
Selección de sesión activa → Lista de estudiantes → 
Marcar asistencia (presente/ausente/tarde) → Guardar → 
Confirmación de registro exitoso
```

*(Este flujo debe representarse gráficamente, por ejemplo en Figma o draw.io, mostrando pantallas y decisiones del usuario.)*

### 4.2 Mock-ups
Pantallas clave a prototipar (prototipo navegable en HTML, en desarrollo en VS Code):
- Pantalla de inicio de sesión (login).
- Pantalla de selección de curso y sesión de laboratorio.
- Pantalla de toma de asistencia (lista de estudiantes con checkboxes/estados).
- Pantalla de historial de asistencia del estudiante.
- Pantalla de generación de reportes.
- Pantalla de justificación de inasistencias (HU07) — pendiente de agregar al prototipo.

### 4.3 Diagramas

**Diagrama de casos de uso** — actores: Docente, Estudiante, Administrador, Coordinador. Casos: Registrar asistencia, Consultar historial, Crear sesión, Generar reporte, Gestionar estudiantes, Recibir alerta de riesgo, Justificar inasistencia, Corregir registro, Configurar laboratorios, Recibir alertas automáticas.

**Diagrama de clases (preliminar):**
- `Usuario` (id, nombre, correo) — clase base de `Estudiante`, `Docente`, `Administrador`, `Coordinador`
- `Estudiante` (código, activo)
- `Curso` (id, nombre, grupo)
- `Laboratorio` (id, nombre, ubicación, capacidad, horarioDisponible, estado)
- `Sesion` (id, fecha, hora, tema)
- `Asistencia` (id, estado, horaRegistro)
- `Justificacion` (id, archivoAdjunto, estado, fechaSubida)
- `EdicionAuditoria` (id, valorAnterior, valorNuevo, fechaEdicion)
- Relaciones: `Curso` 1..* `Sesion`, `Laboratorio` 1..* `Sesion`, `Sesion` 1..* `Asistencia`, `Estudiante` 1..* `Asistencia`, `Asistencia` 1..0..1 `Justificacion`, `Asistencia` 1..* `EdicionAuditoria`

**Diagrama de secuencia** — ejemplo "Registrar asistencia": Docente → Interfaz → Controlador → BaseDeDatos → Confirmación → Interfaz → Docente.

**Diagrama entidad-relación (ER):** mismas entidades del diagrama de clases, con llaves primarias y foráneas definidas para el modelo relacional.

*(Cada diagrama debe elaborarse en una herramienta como draw.io, Lucidchart o StarUML e insertarse como imagen en la wiki; los de clases, ER y secuencia ya se generaron como referencia.)*

### 4.4 Herramientas y tecnologías (stack definitivo)

| Herramienta/Tecnología | Uso | Justificación |
|---|---|---|
| Node.js + NestJS (TypeScript) | Backend | Arquitectura modular con inyección de dependencias nativa; conceptos equivalentes a Spring Boot pero en un lenguaje que el equipo quiere aprender |
| React (con TypeScript) | Frontend | Mismo lenguaje (TypeScript) que el backend; el equipo eligió aprender algo nuevo en vez de usar Angular, que ya dominan de otros proyectos |
| MySQL en la nube (Aiven, Free Tier) | Base de datos | Cumple la instrucción del profesor de no usar base de datos local; el plan gratuito de Aiven no tiene fecha de expiración |
| Render o Railway | Despliegue backend | Soportan procesos persistentes, necesario para un servidor Node/NestJS corriendo todo el tiempo |
| Vercel o Netlify | Despliegue frontend | Despliegue automático conectado al repositorio de GitHub |
| Git/GitHub | Control de versiones y wiki | Facilita el trabajo colaborativo y la documentación del proyecto |
| Figma o draw.io | Mock-ups y diagramas | Herramientas gratuitas y estándar para prototipado y diagramación |

**Por qué se cambió de Java/Spring Boot a NestJS:** el equipo ya usó Java/Spring Boot en otros proyectos del semestre (CampusFlow, gestor-productos); el objetivo con este proyecto es aprender algo nuevo sin arriesgar el avance del curso. NestJS está inspirado directamente en Angular y comparte filosofía con Spring Boot (módulos, controladores, servicios, inyección de dependencias por decoradores), así que los conceptos de arquitectura se transfieren directo, y patrones como Singleton (vía el contenedor de inyección de dependencias), Repository y Factory/Strategy se aplican igual de fácil que en Spring.

---

## 5. Interacción con Stakeholders

Durante esta etapa se socializaron los requerimientos preliminares con los interesados del proyecto (docente del curso en representación del cliente, y/o auxiliares de laboratorio como usuarios finales).

**Ejemplo de observaciones recogidas y ajustes derivados:**
- Observación: "Se debe distinguir entre llegada tarde y ausencia total, no solo presente/ausente." → Ajuste: se agregó el estado "tarde" en las historias de usuario y el modelo de datos.
- Observación: "Los reportes deben poder filtrarse por docente, no solo por curso." → Ajuste: se incluyó el filtro por docente en HU04.
- Observación: "Debe quedar registrada la hora exacta de la asistencia para evitar disputas." → Ajuste: se añadió el campo `horaRegistro` en la entidad Asistencia.
- Observación (perspectiva estudiante): "Si tengo una incapacidad médica, no debería contar como falta." → Ajuste: se agregó HU07 (justificación de inasistencias) con estado "justificado".
- Observación (perspectiva estudiante): "Quiero enterarme antes de quedar en riesgo de perder la materia, no después." → Ajuste: se agregó HU06 (alerta temprana de asistencia).

---

## 6. Sustentación

- **Presentación formal del avance:** exposición del contexto, historias de usuario, diseño y decisiones tomadas ante el docente y los compañeros.
- **Defensa de decisiones:** justificación de por qué se eligieron ciertas tecnologías (incluyendo el cambio de Spring Boot a NestJS), por qué se priorizaron ciertos requerimientos no funcionales, y cómo el diseño responde a las necesidades identificadas.
- **Capacidad de respuesta:** disposición a recibir observaciones durante la sustentación y explicar cómo se incorporarán en el siguiente avance.

---

## 7. Entregables

- **Link a página Wiki** (en GitHub, siguiendo el formato de ejemplo indicado) con todo el contenido anterior organizado por secciones.
- **Diapositivas para sustentar**, con un resumen visual del contexto, historias de usuario clave, diagramas y decisiones de diseño.
