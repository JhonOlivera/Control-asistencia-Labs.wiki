<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentación del Proyecto</h1>
<h2>Sistema de Control de Asistencia en los Laboratorios — Universidad de Ibagué</h2>
<hr>
<h2>1. Contexto del Trabajo</h2>
<p>El problema que resuelve este proyecto es del <strong>laboratorio</strong>, no del docente: cada laboratorio necesita saber con certeza quién asistió a cada una de sus sesiones. Hoy ese registro se hace de forma manual, con listas físicas o planillas de Excel que el encargado del laboratorio diligencia al inicio de cada sesión. Esto genera pérdida de tiempo, errores de digitación, extravío de formatos y dificultad para consultar el historial de asistencia de un estudiante o generar reportes por curso o periodo académico.</p>
<p>El proyecto <strong>Sistema de Control de Asistencia en los Laboratorios</strong> resuelve esto digitalizando el flujo alrededor de la <strong>sesión de laboratorio</strong>, no alrededor del docente. El flujo real es:</p>
<ol>
<li>El <strong>administrador</strong> (encargado del laboratorio) inicia sesión con Google y <strong>abre una sesión</strong> de laboratorio, asociada a un curso, fecha y hora dentro del horario disponible de ese laboratorio.</li>
<li>El sistema <strong>envía por correo un enlace único</strong> a cada estudiante activo matriculado en el curso de esa sesión.</li>
<li>El <strong>estudiante registra su asistencia con un solo clic</strong> en ese enlace — <strong>sin iniciar sesión</strong> —, y el sistema determina automáticamente si llegó a tiempo o tarde.</li>
<li>El administrador <strong>cierra la sesión</strong> cuando termina.</li>
</ol>
<p><strong>¿A quién impacta?</strong></p>
<ul>
<li><strong>Laboratorios y sus encargados (administradores):</strong> hoy llevan el control manualmente; con el sistema abren y cierran sesiones, gestionan estudiantes y laboratorios, y consultan quién asistió.</li>
<li><strong>Estudiantes:</strong> confirman su asistencia con un clic, sin necesidad de crear una cuenta ni iniciar sesión.</li>
<li><strong>Docentes:</strong> pueden iniciar sesión con Google; la consulta de reportes diferenciada por docente está <strong>prevista</strong> para una siguiente iteración.</li>
<li><strong>Coordinación académica:</strong> reportes consolidados y alertas automáticas de estudiantes en riesgo están <strong>previstos</strong> para una siguiente iteración.</li>
</ul>
<p><strong>Funcionalidades del sistema:</strong></p>
<p><em>Implementadas:</em></p>
<ul>
<li>Inicio de sesión con Google para administradores y docentes.</li>
<li>Registro y gestión de estudiantes y laboratorios.</li>
<li>Apertura y cierre de sesiones de laboratorio (fecha, hora, curso, laboratorio), validando horario, disponibilidad, sesiones duplicadas y capacidad.</li>
<li>Envío automático de enlaces de asistencia por correo a los estudiantes activos del curso.</li>
<li>Registro de asistencia (presente o tarde) mediante el enlace, sin inicio de sesión del estudiante.</li>
<li>Dashboard con resumen de asistencia y estudiantes en riesgo.</li>
</ul>
<p><em>Previstas (siguientes iteraciones):</em></p>
<ul>
<li>Corrección de registros de asistencia con auditoría.</li>
<li>Justificación de inasistencias.</li>
<li>Reportes con filtros y exportación; reportes diferenciados por docente y coordinador.</li>
<li>Alertas automáticas por bajo porcentaje de asistencia, para el estudiante y para coordinación.</li>
</ul>
<hr>
<h2>2. Historias de Usuario</h2>
<p><strong>HU01 — Registrar asistencia</strong></p>
<blockquote>
<p>Como <strong>administrador del laboratorio</strong>, quiero que el sistema <strong>registre automáticamente la asistencia cuando el estudiante confirma por el enlace que le llega al correo</strong> para <strong>llevar un control confiable sin depender de listas físicas ni de que alguien marque manualmente a cada estudiante</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>Dado que el administrador abrió una sesión y envió los enlaces, cuando un estudiante hace clic en el suyo, el sistema registra su asistencia como presente o tarde según la hora y el margen de tolerancia configurado.</li>
<li>El sistema guarda la hora exacta del registro.</li>
<li>No se permite registrar asistencia dos veces para el mismo estudiante en la misma sesión (el enlace solo se puede usar una vez).</li>
</ul>
<p><em>Estado: <strong>Parcial</strong></em> — el registro automático de presente/tarde vía enlace ya funciona; falta que el administrador pueda marcar manualmente a un estudiante que no usó el enlace y corregir registros ya guardados (ver HU08).</p>
<p><strong>HU02 — Consultar historial de asistencia</strong></p>
<blockquote>
<p>Como <strong>estudiante</strong>, quiero <strong>confirmar que mi asistencia a una sesión quedó registrada correctamente al usar el enlace, y más adelante poder ver mi historial completo</strong> para <strong>verificar que mis registros sean correctos</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>Al hacer clic en el enlace, el estudiante ve una confirmación con el estado registrado (presente o tarde) para esa sesión.</li>
<li>El administrador puede consultar el historial de asistencia de cada estudiante desde el panel.</li>
<li>Pendiente: el estudiante todavía no puede consultar el historial de todas sus sesiones ni el porcentaje de asistencia acumulado, porque no inicia sesión en el sistema.</li>
</ul>
<p><em>Estado: <strong>Parcial</strong></em> — implementadas la confirmación puntual por sesión y la consulta de historial por parte del administrador; la consulta directa por el estudiante está pendiente.</p>
<p><strong>HU03 — Registrar una nueva sesión de laboratorio</strong></p>
<blockquote>
<p>Como <strong>administrador del laboratorio</strong>, quiero <strong>abrir una nueva sesión con fecha, hora, curso y laboratorio asociado, dentro del horario disponible del laboratorio,</strong> para <strong>poder convocar a los estudiantes y luego registrar su asistencia</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema exige fecha, hora, laboratorio y curso antes de crear la sesión.</li>
<li>El sistema valida que el laboratorio esté activo y que la fecha/hora esté dentro de su horario disponible.</li>
<li>No se permite crear dos sesiones abiertas para el mismo laboratorio en la misma fecha y hora.</li>
<li>El sistema valida la capacidad del laboratorio al crear la sesión.</li>
</ul>
<p><em>Estado: <strong>Cumple.</strong></em></p>
<p><strong>HU04 — Generar reporte de asistencia</strong></p>
<blockquote>
<p>Como <strong>docente o coordinador académico</strong>, quiero <strong>consultar un reporte de asistencia por curso</strong> para <strong>identificar estudiantes con baja asistencia</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El reporte permite identificar estudiantes con bajo porcentaje de asistencia (implementado como resumen y lista "en riesgo" en el dashboard).</li>
<li>Previsto: reportes diferenciados por docente (sus propios cursos) y por coordinador (consolidado entre cursos y laboratorios).</li>
<li>Previsto: filtrado por rango de fechas y exportación (PDF/Excel).</li>
</ul>
<p><em>Estado: <strong>Parcial</strong></em> — existe un reporte global sin diferenciación por rol, filtros avanzados ni exportación.</p>
<p><strong>HU05 — Gestionar estudiantes</strong></p>
<blockquote>
<p>Como <strong>administrador del laboratorio</strong>, quiero <strong>registrar, editar o inactivar estudiantes</strong> para <strong>mantener actualizada la base de datos académica</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema valida que el código de estudiante sea único (y también el correo).</li>
<li>No se puede eliminar un estudiante con registros de asistencia asociados (solo inactivar).</li>
<li>Un estudiante inactivo deja de recibir enlaces de asistencia, y su historial se conserva.</li>
</ul>
<p><em>Estado: <strong>Cumple</strong></em> — CRUD completo con búsqueda y filtro por estado. La matrícula de estudiantes en cursos desde la interfaz queda para una siguiente iteración.</p>
<p><strong>HU06 — Recibir alerta de riesgo por baja asistencia</strong></p>
<blockquote>
<p>Como <strong>estudiante</strong>, quiero que el sistema <strong>calcule mi porcentaje de asistencia y avise cuando se acerque al umbral mínimo (75%)</strong> para <strong>poder reaccionar antes de perder la materia por faltas</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema calcula el porcentaje de asistencia a partir de los registros de presente/tarde de cada sesión.</li>
<li>Pendiente: el envío automático de la notificación (correo o dentro de la plataforma) al estudiante y a coordinación todavía no está implementado.</li>
</ul>
<p><em>Estado: <strong>Parcial</strong></em> — el cálculo existe como base para el dashboard; la alerta automática está pendiente.</p>
<p><strong>HU07 — Justificar una inasistencia</strong></p>
<blockquote>
<p>Como <strong>estudiante</strong>, quiero <strong>adjuntar un soporte (incapacidad médica, excusa académica) a una sesión donde falté</strong> para <strong>que mi ausencia no cuente en contra de mi porcentaje si es aprobada</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El estudiante puede subir un archivo (PDF/imagen) asociado a una sesión específica dentro de un plazo máximo (ej. 3 días hábiles).</li>
<li>La justificación queda en estado "pendiente" hasta que el administrador o coordinación la apruebe o rechace.</li>
<li>Si se aprueba, el estado de esa sesión cambia de "ausente" a "justificado" y no afecta el cálculo de asistencia mínima.</li>
</ul>
<p><em>Estado: <strong>Pendiente / fuera de alcance de este avance.</strong></em></p>
<p><strong>HU08 — Corregir un registro de asistencia erróneo</strong></p>
<blockquote>
<p>Como <strong>administrador del laboratorio</strong>, quiero <strong>poder editar el estado de asistencia de un estudiante después de cerrada la sesión</strong> para <strong>corregir errores sin tener que anular toda la sesión</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>La edición solo es posible dentro de una ventana de tiempo definida (ej. 48 horas después de cerrada la sesión).</li>
<li>Todo cambio queda registrado en un historial de auditoría (quién cambió, cuándo, de qué estado a qué estado).</li>
<li>El estudiante puede ver que su registro fue modificado (transparencia).</li>
</ul>
<p><em>Estado: <strong>Pendiente / fuera de alcance de este avance.</strong></em></p>
<p><strong>HU09 — Configurar laboratorios y horarios disponibles</strong></p>
<blockquote>
<p>Como <strong>administrador del laboratorio</strong>, quiero <strong>registrar los laboratorios existentes con su capacidad y horario disponible</strong> para <strong>evitar que se agenden sesiones en espacios ya ocupados, inexistentes o fuera de horario</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema valida que no se cree una sesión en un laboratorio fuera de su horario de disponibilidad.</li>
<li>Se puede poner un laboratorio en mantenimiento para bloquear temporalmente su uso.</li>
<li>El número de estudiantes citados no puede superar la capacidad registrada del laboratorio.</li>
</ul>
<p><em>Estado: <strong>Cumple.</strong></em></p>
<p><strong>HU10 — Recibir alertas automáticas de estudiantes en riesgo</strong></p>
<blockquote>
<p>Como <strong>coordinador académico</strong>, quiero <strong>recibir un resumen automático (semanal o mensual) de estudiantes por debajo del umbral de asistencia</strong> para <strong>intervenir a tiempo sin tener que generar el reporte manualmente cada vez</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema envía el resumen sin que el coordinador tenga que solicitarlo cada vez.</li>
<li>El resumen incluye estudiante, curso, laboratorio y porcentaje actual.</li>
<li>Se puede configurar la frecuencia del envío (semanal/mensual) y el umbral que dispara la inclusión en el resumen.</li>
</ul>
<p><em>Estado: <strong>Pendiente / fuera de alcance de este avance.</strong></em></p>
<hr>
<h2>3. Requerimientos No Funcionales</h2>
<p>Clasificados por atributo de calidad (ISO/IEC 25010) y ordenados por prioridad:</p>

# | Requerimiento no funcional | Atributo de calidad | Prioridad
-- | -- | -- | --
RNF01 | El sistema debe responder a consultas de asistencia en menos de 2 segundos | Eficiencia / Rendimiento | Alta
RNF02 | Los datos de asistencia no deben perderse ante fallos del sistema (respaldo periódico) | Fiabilidad | Alta
RNF03 | Solo el administrador autenticado (Google) abre y cierra sesiones y gestiona los datos; el estudiante registra su asistencia mediante un enlace único, de un solo uso y con vencimiento | Seguridad | Alta
RNF04 | La interfaz debe ser comprensible para un administrador sin conocimientos técnicos, sin necesidad de capacitación extensa | Usabilidad | Media
RNF05 | El sistema debe poder soportar el crecimiento en número de estudiantes y laboratorios sin degradar el rendimiento | Escalabilidad | Media
RNF06 | El código debe estar modularizado para facilitar el mantenimiento y la incorporación de nuevas funcionalidades | Mantenibilidad | Media
RNF07 | El sistema debe ser compatible con navegadores modernos (Chrome, Firefox, Edge) y adaptarse a pantallas de celular | Portabilidad | Baja
RNF08 | Toda edición a un registro de asistencia ya guardado debe quedar auditada (usuario, fecha, valor anterior y nuevo) | Trazabilidad / Seguridad | Alta


<hr>
<h2>5. Interacción con Stakeholders</h2>
<p>Durante esta etapa se socializaron los requerimientos preliminares con los interesados del proyecto (docente del curso en representación del cliente, y/o auxiliares de laboratorio como usuarios finales).</p>
<p><strong>Ejemplo de observaciones recogidas y ajustes derivados:</strong></p>
<ul>
<li>Observación: "Se debe distinguir entre llegada tarde y ausencia total, no solo presente/ausente." → Ajuste: se agregó el estado "tarde" en las historias de usuario y el modelo de datos.</li>
<li>Observación: "Debe quedar registrada la hora exacta de la asistencia para evitar disputas." → Ajuste: se añadió el campo <code>horaRegistro</code> en la entidad Asistencia.</li>
<li>Observación (perspectiva estudiante): "Si tengo una incapacidad médica, no debería contar como falta." → Ajuste: se agregó HU07 (justificación de inasistencias) con estado "justificado".</li>
<li>Observación (perspectiva estudiante): "Quiero enterarme antes de quedar en riesgo de perder la materia, no después." → Ajuste: se agregó HU06 (alerta temprana de asistencia).</li>
<li>Observación (perspectiva del cliente, corte 1): "El foco debe ser el laboratorio, no el docente; la sesión pertenece a un laboratorio y la abre su encargado." → Ajuste: se reencuadró el contexto y las historias de usuario alrededor del laboratorio y del administrador, y se cambió la toma de asistencia por escaneo de QR a confirmación por enlace enviado al correo del estudiante, sin que este inicie sesión.</li>
</ul>
<hr>
<h2>6. Sustentación</h2>
<ul>
<li><strong>Presentación formal del avance:</strong> exposición del contexto, historias de usuario, diseño y decisiones tomadas ante el docente y los compañeros.</li>
<li><strong>Defensa de decisiones:</strong> justificación de por qué se eligieron ciertas tecnologías, por qué se priorizaron ciertos requerimientos no funcionales, y cómo el diseño responde a las necesidades identificadas.</li>
<li><strong>Capacidad de respuesta:</strong> disposición a recibir observaciones durante la sustentación y explicar cómo se incorporarán en el siguiente avance.</li>
</ul>
<hr>
<h2>7. Entregables</h2>
<ul>
<li><strong>Link a página Wiki</strong> (en GitHub, siguiendo el formato de ejemplo indicado) con todo el contenido anterior organizado por secciones.</li>
<li><strong>Diapositivas para sustentar</strong>, con un resumen visual del contexto, historias de usuario clave, diagramas y decisiones de diseño.</li>
<li><strong>Prototipo funcional</strong> desplegado y repositorio de Git.</li>
</ul>
<hr>
<h2>8. Fase inicial (Avance 1)</h2>
<p>En el primer avance, el contexto y las historias de usuario se plantearon centrados en el <strong>docente</strong>: se imaginó que el docente pasaría lista escaneando el QR del carné estudiantil desde su propia vista, y que el estudiante consultaría su historial iniciando sesión. El profesor-cliente indicó que el foco debía ser el <strong>laboratorio</strong>, no el docente, por lo que esa versión inicial fue reemplazada en el Avance 2 (secciones 1 y 2) por un flujo centrado en la sesión de laboratorio, con confirmación de asistencia por enlace y sin inicio de sesión del estudiante.</p>
<p>Contexto original planteado en el Avance 1, conservado aquí como referencia histórica:</p>
<blockquote>
<p>Actualmente, el registro de asistencia a las prácticas de laboratorio en la Universidad de Ibagué se realiza de manera manual, mediante listas físicas o planillas de Excel que el docente o el auxiliar de laboratorio diligencian al inicio de cada sesión. Este proceso genera pérdida de tiempo, errores de digitación, extravío de formatos y dificultad para consultar el historial de asistencia de un estudiante o generar reportes por curso o periodo académico.</p>
<p>El proyecto <strong>Sistema de Control de Asistencia en los Laboratorios</strong> busca resolver esta problemática mediante una aplicación que permita registrar y consultar la asistencia de forma digital, rápida y confiable.</p>
<p>La toma de asistencia se planteó inicialmente mediante escaneo del QR del carné estudiantil desde la vista del docente, en lugar del enlace por correo que finalmente se implementó.</p>
</blockquote>
<hr>
<h2>9. Estado del prototipo (Avance 2)</h2>
<p><strong>Autenticación:</strong> login con Google implementado para administradores y docentes (OAuth2 + JWT); los estudiantes no inician sesión — confirman su asistencia por el enlace que reciben por correo.</p>
<p><strong>Despliegue:</strong></p>
<ul>
<li>Base de datos: MySQL en Aiven (nube).</li>
<li>Backend: desplegado en Render — https://control-asistencia-api-e8u5.onrender.com</li>
<li>Frontend: desplegado en Vercel — https://control-asistencia-labs.vercel.app</li>
<li>Las credenciales y URLs de cada entorno (base de datos, SMTP, Google OAuth, JWT, URL del frontend) se configuran como variables de entorno en cada plataforma, no en el repositorio.</li>
</ul>
<p><strong>Pantallas implementadas:</strong></p>
<ul>
<li>Sesiones (abrir, cerrar, enviar enlaces de asistencia).</li>
<li>Dashboard.</li>
<li>Laboratorios.</li>
<li>Estudiantes.</li>
<li>Confirmación pública de asistencia.</li>
<li>Modo claro/oscuro, con diseño responsive.</li>
</ul>
<p><strong>Avance estimado:</strong> ≈50% de las historias de usuario (3 completas, 4 parciales, 3 pendientes; ver el estado detallado de cada una en la sección 2).</p>
<p><strong>Limitaciones conocidas:</strong></p>
<ul>
<li>La matrícula de estudiantes en cursos se carga por datos iniciales (seed); todavía no hay una pantalla para matricular estudiantes en cursos (siguiente iteración).</li>
<li>No hay diferenciación de permisos por rol: cualquier usuario autenticado (administrador o docente) accede a las mismas pantallas. El rol Coordinador aún no tiene inicio de sesión.</li>
<li>No hay envío automático de alertas por bajo porcentaje de asistencia (HU06 y HU10 pendientes en ese punto).</li>
<li>El envío de correos funciona en el entorno local; en el servidor gratuito de producción el puerto SMTP está restringido, por lo que se evalúa un proveedor de correo por API HTTPS.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Documentación del Proyecto
## Sistema de Control de Asistencia en los Laboratorios — Universidad de Ibagué

---

## 1. Contexto del Trabajo

El problema que resuelve este proyecto es del **laboratorio**, no del docente: cada laboratorio necesita saber con certeza quién asistió a cada una de sus sesiones. Hoy ese registro se hace de forma manual, con listas físicas o planillas de Excel que el encargado del laboratorio diligencia al inicio de cada sesión. Esto genera pérdida de tiempo, errores de digitación, extravío de formatos y dificultad para consultar el historial de asistencia de un estudiante o generar reportes por curso o periodo académico.

El proyecto **Sistema de Control de Asistencia en los Laboratorios** resuelve esto digitalizando el flujo alrededor de la **sesión de laboratorio**, no alrededor del docente. El flujo real es:

1. El **administrador** (encargado del laboratorio) inicia sesión con Google y **abre una sesión** de laboratorio, asociada a un curso, fecha y hora dentro del horario disponible de ese laboratorio.
2. El sistema **envía por correo un enlace único** a cada estudiante activo matriculado en el curso de esa sesión.
3. El **estudiante registra su asistencia con un solo clic** en ese enlace — **sin iniciar sesión** —, y el sistema determina automáticamente si llegó a tiempo o tarde.
4. El administrador **cierra la sesión** cuando termina.

**¿A quién impacta?**
- **Laboratorios y sus encargados (administradores):** hoy llevan el control manualmente; con el sistema abren y cierran sesiones, gestionan estudiantes y laboratorios, y consultan quién asistió.
- **Estudiantes:** confirman su asistencia con un clic, sin necesidad de crear una cuenta ni iniciar sesión.
- **Docentes:** pueden iniciar sesión con Google; la consulta de reportes diferenciada por docente está **prevista** para una siguiente iteración.
- **Coordinación académica:** reportes consolidados y alertas automáticas de estudiantes en riesgo están **previstos** para una siguiente iteración.

**Funcionalidades del sistema:**

*Implementadas:*
- Inicio de sesión con Google para administradores y docentes.
- Registro y gestión de estudiantes y laboratorios.
- Apertura y cierre de sesiones de laboratorio (fecha, hora, curso, laboratorio), validando horario, disponibilidad, sesiones duplicadas y capacidad.
- Envío automático de enlaces de asistencia por correo a los estudiantes activos del curso.
- Registro de asistencia (presente o tarde) mediante el enlace, sin inicio de sesión del estudiante.
- Dashboard con resumen de asistencia y estudiantes en riesgo.

*Previstas (siguientes iteraciones):*
- Corrección de registros de asistencia con auditoría.
- Justificación de inasistencias.
- Reportes con filtros y exportación; reportes diferenciados por docente y coordinador.
- Alertas automáticas por bajo porcentaje de asistencia, para el estudiante y para coordinación.

---

## 2. Historias de Usuario

**HU01 — Registrar asistencia**
> Como **administrador del laboratorio**, quiero que el sistema **registre automáticamente la asistencia cuando el estudiante confirma por el enlace que le llega al correo** para **llevar un control confiable sin depender de listas físicas ni de que alguien marque manualmente a cada estudiante**.

*Criterios de aceptación:*
- Dado que el administrador abrió una sesión y envió los enlaces, cuando un estudiante hace clic en el suyo, el sistema registra su asistencia como presente o tarde según la hora y el margen de tolerancia configurado.
- El sistema guarda la hora exacta del registro.
- No se permite registrar asistencia dos veces para el mismo estudiante en la misma sesión (el enlace solo se puede usar una vez).

*Estado: **Parcial*** — el registro automático de presente/tarde vía enlace ya funciona; falta que el administrador pueda marcar manualmente a un estudiante que no usó el enlace y corregir registros ya guardados (ver HU08).

**HU02 — Consultar historial de asistencia**
> Como **estudiante**, quiero **confirmar que mi asistencia a una sesión quedó registrada correctamente al usar el enlace, y más adelante poder ver mi historial completo** para **verificar que mis registros sean correctos**.

*Criterios de aceptación:*
- Al hacer clic en el enlace, el estudiante ve una confirmación con el estado registrado (presente o tarde) para esa sesión.
- El administrador puede consultar el historial de asistencia de cada estudiante desde el panel.
- Pendiente: el estudiante todavía no puede consultar el historial de todas sus sesiones ni el porcentaje de asistencia acumulado, porque no inicia sesión en el sistema.

*Estado: **Parcial*** — implementadas la confirmación puntual por sesión y la consulta de historial por parte del administrador; la consulta directa por el estudiante está pendiente.

**HU03 — Registrar una nueva sesión de laboratorio**
> Como **administrador del laboratorio**, quiero **abrir una nueva sesión con fecha, hora, curso y laboratorio asociado, dentro del horario disponible del laboratorio,** para **poder convocar a los estudiantes y luego registrar su asistencia**.

*Criterios de aceptación:*
- El sistema exige fecha, hora, laboratorio y curso antes de crear la sesión.
- El sistema valida que el laboratorio esté activo y que la fecha/hora esté dentro de su horario disponible.
- No se permite crear dos sesiones abiertas para el mismo laboratorio en la misma fecha y hora.
- El sistema valida la capacidad del laboratorio al crear la sesión.

*Estado: **Cumple.***

**HU04 — Generar reporte de asistencia**
> Como **docente o coordinador académico**, quiero **consultar un reporte de asistencia por curso** para **identificar estudiantes con baja asistencia**.

*Criterios de aceptación:*
- El reporte permite identificar estudiantes con bajo porcentaje de asistencia (implementado como resumen y lista "en riesgo" en el dashboard).
- Previsto: reportes diferenciados por docente (sus propios cursos) y por coordinador (consolidado entre cursos y laboratorios).
- Previsto: filtrado por rango de fechas y exportación (PDF/Excel).

*Estado: **Parcial*** — existe un reporte global sin diferenciación por rol, filtros avanzados ni exportación.

**HU05 — Gestionar estudiantes**
> Como **administrador del laboratorio**, quiero **registrar, editar o inactivar estudiantes** para **mantener actualizada la base de datos académica**.

*Criterios de aceptación:*
- El sistema valida que el código de estudiante sea único (y también el correo).
- No se puede eliminar un estudiante con registros de asistencia asociados (solo inactivar).
- Un estudiante inactivo deja de recibir enlaces de asistencia, y su historial se conserva.

*Estado: **Cumple*** — CRUD completo con búsqueda y filtro por estado. La matrícula de estudiantes en cursos desde la interfaz queda para una siguiente iteración.

**HU06 — Recibir alerta de riesgo por baja asistencia**
> Como **estudiante**, quiero que el sistema **calcule mi porcentaje de asistencia y avise cuando se acerque al umbral mínimo (75%)** para **poder reaccionar antes de perder la materia por faltas**.

*Criterios de aceptación:*
- El sistema calcula el porcentaje de asistencia a partir de los registros de presente/tarde de cada sesión.
- Pendiente: el envío automático de la notificación (correo o dentro de la plataforma) al estudiante y a coordinación todavía no está implementado.

*Estado: **Parcial*** — el cálculo existe como base para el dashboard; la alerta automática está pendiente.

**HU07 — Justificar una inasistencia**
> Como **estudiante**, quiero **adjuntar un soporte (incapacidad médica, excusa académica) a una sesión donde falté** para **que mi ausencia no cuente en contra de mi porcentaje si es aprobada**.

*Criterios de aceptación:*
- El estudiante puede subir un archivo (PDF/imagen) asociado a una sesión específica dentro de un plazo máximo (ej. 3 días hábiles).
- La justificación queda en estado "pendiente" hasta que el administrador o coordinación la apruebe o rechace.
- Si se aprueba, el estado de esa sesión cambia de "ausente" a "justificado" y no afecta el cálculo de asistencia mínima.

*Estado: **Pendiente / fuera de alcance de este avance.***

**HU08 — Corregir un registro de asistencia erróneo**
> Como **administrador del laboratorio**, quiero **poder editar el estado de asistencia de un estudiante después de cerrada la sesión** para **corregir errores sin tener que anular toda la sesión**.

*Criterios de aceptación:*
- La edición solo es posible dentro de una ventana de tiempo definida (ej. 48 horas después de cerrada la sesión).
- Todo cambio queda registrado en un historial de auditoría (quién cambió, cuándo, de qué estado a qué estado).
- El estudiante puede ver que su registro fue modificado (transparencia).

*Estado: **Pendiente / fuera de alcance de este avance.***

**HU09 — Configurar laboratorios y horarios disponibles**
> Como **administrador del laboratorio**, quiero **registrar los laboratorios existentes con su capacidad y horario disponible** para **evitar que se agenden sesiones en espacios ya ocupados, inexistentes o fuera de horario**.

*Criterios de aceptación:*
- El sistema valida que no se cree una sesión en un laboratorio fuera de su horario de disponibilidad.
- Se puede poner un laboratorio en mantenimiento para bloquear temporalmente su uso.
- El número de estudiantes citados no puede superar la capacidad registrada del laboratorio.

*Estado: **Cumple.***

**HU10 — Recibir alertas automáticas de estudiantes en riesgo**
> Como **coordinador académico**, quiero **recibir un resumen automático (semanal o mensual) de estudiantes por debajo del umbral de asistencia** para **intervenir a tiempo sin tener que generar el reporte manualmente cada vez**.

*Criterios de aceptación:*
- El sistema envía el resumen sin que el coordinador tenga que solicitarlo cada vez.
- El resumen incluye estudiante, curso, laboratorio y porcentaje actual.
- Se puede configurar la frecuencia del envío (semanal/mensual) y el umbral que dispara la inclusión en el resumen.

*Estado: **Pendiente / fuera de alcance de este avance.***

---

## 3. Requerimientos No Funcionales

Clasificados por atributo de calidad (ISO/IEC 25010) y ordenados por prioridad:

| # | Requerimiento no funcional | Atributo de calidad | Prioridad |
|---|------------------------------|----------------------|-----------|
| RNF01 | El sistema debe responder a consultas de asistencia en menos de 2 segundos | Eficiencia / Rendimiento | Alta |
| RNF02 | Los datos de asistencia no deben perderse ante fallos del sistema (respaldo periódico) | Fiabilidad | Alta |
| RNF03 | Solo el administrador autenticado (Google) abre y cierra sesiones y gestiona los datos; el estudiante registra su asistencia mediante un enlace único, de un solo uso y con vencimiento | Seguridad | Alta |
| RNF04 | La interfaz debe ser comprensible para un administrador sin conocimientos técnicos, sin necesidad de capacitación extensa | Usabilidad | Media |
| RNF05 | El sistema debe poder soportar el crecimiento en número de estudiantes y laboratorios sin degradar el rendimiento | Escalabilidad | Media |
| RNF06 | El código debe estar modularizado para facilitar el mantenimiento y la incorporación de nuevas funcionalidades | Mantenibilidad | Media |
| RNF07 | El sistema debe ser compatible con navegadores modernos (Chrome, Firefox, Edge) y adaptarse a pantallas de celular | Portabilidad | Baja |
| RNF08 | Toda edición a un registro de asistencia ya guardado debe quedar auditada (usuario, fecha, valor anterior y nuevo) | Trazabilidad / Seguridad | Alta |

---

## 4. Diseño

### 4.1 User Flow

Recorrido principal del sistema:

1. **Administrador:** inicia sesión con Google → entra al panel → abre una sesión de laboratorio (curso, laboratorio, fecha y hora) → el sistema valida horario, capacidad y duplicados → el sistema envía los enlaces por correo a los estudiantes activos del curso → el administrador consulta quién asistió y cierra la sesión.
2. **Estudiante (sin iniciar sesión):** recibe el correo → hace clic en su enlace único → el sistema registra su asistencia como presente o tarde y le muestra la confirmación. Si el enlace venció o ya se usó, el sistema lo informa.

Diagrama elaborado en draw.io (ver página de diagramas).

### 4.2 Mock-ups
Pantallas prototipadas (prototipo navegable en HTML) y luego implementadas en la aplicación real:
- Inicio de sesión con Google.
- Sesiones de laboratorio (abrir, cerrar, enviar enlaces).
- Laboratorios y horarios.
- Estudiantes.
- Dashboard de asistencia.
- Confirmación pública de asistencia (enlace del correo).
- [[Abrir el mock-up navegable](https://jhonolivera.github.io/Control-asistencia-Labs/mockup/)](https://jhonolivera.github.io/Control-asistencia-Labs/mockup/)

Pantallas previstas pero no implementadas: justificación de inasistencias (HU07) y corrección de registros (HU08).

### 4.3 Diagramas

**Diagrama de clases:**
- `Usuario` (id, nombre, correo) — base de `Administrador` y `Docente`.
- `Estudiante` (código, nombre, correo, activo).
- `Curso` (id, nombre, grupo).
- `Laboratorio` (id, nombre, ubicación, capacidad, horarioDisponible, estado: ACTIVO / EN_MANTENIMIENTO).
- `Sesion` (id, fecha, hora, estado).
- `Asistencia` (id, estado, horaRegistro).
- `TokenAsistencia` (token, expiración, usado) — enlace único enviado por correo.
- `Justificacion` y `EdicionAuditoria` — modeladas para las HU07 y HU08 (aún sin pantallas).
- Relaciones principales: `Administrador` 1..* `Sesion`, `Curso` 1..* `Sesion`, `Laboratorio` 1..* `Sesion`, `Sesion` 1..* `Asistencia`, `Estudiante` 1..* `Asistencia`, `Curso` *..* `Estudiante` (tabla `curso_estudiante`), `Sesion` 1..* `TokenAsistencia`.

**Diagrama de secuencia — "Abrir sesión y registrar asistencia":** Administrador → Interfaz → Controlador → Servicio de sesiones (valida horario, capacidad y duplicados) → Base de datos; el sistema genera un token por estudiante activo y envía el correo; el estudiante abre el enlace → Controlador → el sistema valida el token y registra presente/tarde → confirmación al estudiante.

**Diagrama entidad-relación (ER):** entidades del modelo relacional con llaves primarias y foráneas, incluida la tabla intermedia `curso_estudiante`.

*(Los diagramas de clases, ER, secuencia y user flow están publicados en sus páginas de la Wiki; el diagrama de casos de uso no aplica para este avance según indicación del profesor.)*

### 4.4 Herramientas y tecnologías (stack definitivo)

| Herramienta/Tecnología | Uso | Justificación |
|---|---|---|
| Java 25 + Spring Boot | Backend | Robusto para aplicaciones web académicas, buen soporte y documentación; el equipo ya lo domina de otros proyectos del semestre |
| Angular | Frontend | Framework estructurado (componentes standalone, TypeScript), coherente con la arquitectura de Spring Boot |
| MySQL en la nube (Aiven, Free Tier) | Base de datos | Cumple la instrucción del profesor de no usar base de datos local |
| Render (Docker) | Despliegue del backend | Soporta procesos persistentes (JVM), necesario para un servidor Spring Boot |
| Vercel | Despliegue del frontend | Despliegue automático conectado al repositorio de GitHub |
| Google OAuth2 + JWT | Autenticación | Inicio de sesión con Google para administradores y docentes |
| Git/GitHub | Control de versiones, wiki y gestión del proyecto | Flujo colaborativo con ramas, PR y revisión |
| draw.io | Diagramas | Herramienta gratuita y estándar para diagramación |

---

## 5. Interacción con Stakeholders

Durante esta etapa se socializaron los requerimientos preliminares con los interesados del proyecto (docente del curso en representación del cliente, y/o auxiliares de laboratorio como usuarios finales).

**Ejemplo de observaciones recogidas y ajustes derivados:**
- Observación: "Se debe distinguir entre llegada tarde y ausencia total, no solo presente/ausente." → Ajuste: se agregó el estado "tarde" en las historias de usuario y el modelo de datos.
- Observación: "Debe quedar registrada la hora exacta de la asistencia para evitar disputas." → Ajuste: se añadió el campo `horaRegistro` en la entidad Asistencia.
- Observación (perspectiva estudiante): "Si tengo una incapacidad médica, no debería contar como falta." → Ajuste: se agregó HU07 (justificación de inasistencias) con estado "justificado".
- Observación (perspectiva estudiante): "Quiero enterarme antes de quedar en riesgo de perder la materia, no después." → Ajuste: se agregó HU06 (alerta temprana de asistencia).
- Observación (perspectiva del cliente, corte 1): "El foco debe ser el laboratorio, no el docente; la sesión pertenece a un laboratorio y la abre su encargado." → Ajuste: se reencuadró el contexto y las historias de usuario alrededor del laboratorio y del administrador, y se cambió la toma de asistencia por escaneo de QR a confirmación por enlace enviado al correo del estudiante, sin que este inicie sesión.

---

## 6. Sustentación

- **Presentación formal del avance:** exposición del contexto, historias de usuario, diseño y decisiones tomadas ante el docente y los compañeros.
- **Defensa de decisiones:** justificación de por qué se eligieron ciertas tecnologías, por qué se priorizaron ciertos requerimientos no funcionales, y cómo el diseño responde a las necesidades identificadas.
- **Capacidad de respuesta:** disposición a recibir observaciones durante la sustentación y explicar cómo se incorporarán en el siguiente avance.

---

## 7. Entregables

- **Link a página Wiki** (en GitHub, siguiendo el formato de ejemplo indicado) con todo el contenido anterior organizado por secciones.
- **Diapositivas para sustentar**, con un resumen visual del contexto, historias de usuario clave, diagramas y decisiones de diseño.
- **Prototipo funcional** desplegado y repositorio de Git.

---

## 8. Fase inicial (Avance 1)

En el primer avance, el contexto y las historias de usuario se plantearon centrados en el **docente**: se imaginó que el docente pasaría lista escaneando el QR del carné estudiantil desde su propia vista, y que el estudiante consultaría su historial iniciando sesión. El profesor-cliente indicó que el foco debía ser el **laboratorio**, no el docente, por lo que esa versión inicial fue reemplazada en el Avance 2 (secciones 1 y 2) por un flujo centrado en la sesión de laboratorio, con confirmación de asistencia por enlace y sin inicio de sesión del estudiante.

Contexto original planteado en el Avance 1, conservado aquí como referencia histórica:

> Actualmente, el registro de asistencia a las prácticas de laboratorio en la Universidad de Ibagué se realiza de manera manual, mediante listas físicas o planillas de Excel que el docente o el auxiliar de laboratorio diligencian al inicio de cada sesión. Este proceso genera pérdida de tiempo, errores de digitación, extravío de formatos y dificultad para consultar el historial de asistencia de un estudiante o generar reportes por curso o periodo académico.
>
> El proyecto **Sistema de Control de Asistencia en los Laboratorios** busca resolver esta problemática mediante una aplicación que permita registrar y consultar la asistencia de forma digital, rápida y confiable.
>
> La toma de asistencia se planteó inicialmente mediante escaneo del QR del carné estudiantil desde la vista del docente, en lugar del enlace por correo que finalmente se implementó.

---

## 9. Estado del prototipo (Avance 2)

**Autenticación:** login con Google implementado para administradores y docentes (OAuth2 + JWT); los estudiantes no inician sesión — confirman su asistencia por el enlace que reciben por correo.

**Despliegue:**
- Base de datos: MySQL en Aiven (nube).
- Backend: desplegado en Render — https://control-asistencia-api-e8u5.onrender.com
- Frontend: desplegado en Vercel — https://control-asistencia-labs.vercel.app
- Las credenciales y URLs de cada entorno (base de datos, SMTP, Google OAuth, JWT, URL del frontend) se configuran como variables de entorno en cada plataforma, no en el repositorio.

**Pantallas implementadas:**
- Sesiones (abrir, cerrar, enviar enlaces de asistencia).
- Dashboard.
- Laboratorios.
- Estudiantes.
- Confirmación pública de asistencia.
- Modo claro/oscuro, con diseño responsive.

**Avance estimado:** ≈50% de las historias de usuario (3 completas, 4 parciales, 3 pendientes; ver el estado detallado de cada una en la sección 2).

**Limitaciones conocidas:**
- La matrícula de estudiantes en cursos se carga por datos iniciales (seed); todavía no hay una pantalla para matricular estudiantes en cursos (siguiente iteración).
- No hay diferenciación de permisos por rol: cualquier usuario autenticado (administrador o docente) accede a las mismas pantallas. El rol Coordinador aún no tiene inicio de sesión.
- No hay envío automático de alertas por bajo porcentaje de asistencia (HU06 y HU10 pendientes en ese punto).
- El envío de correos funciona en el entorno local; en el servidor gratuito de producción el puerto SMTP está restringido, por lo que se evalúa un proveedor de correo por API HTTPS.