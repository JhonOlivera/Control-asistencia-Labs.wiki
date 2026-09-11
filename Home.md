<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Avance 1 de Proyecto — Documentación</h1>
<h2>Sistema de Control de Asistencia en los Laboratorios — Universidad de Ibagué</h2>
<hr>
<h2>1. Contexto del Trabajo</h2>
<p>Actualmente, el registro de asistencia a las prácticas de laboratorio en la Universidad de Ibagué se realiza de manera manual, mediante listas físicas o planillas de Excel que el docente o el auxiliar de laboratorio diligencian al inicio de cada sesión. Este proceso genera pérdida de tiempo, errores de digitación, extravío de formatos y dificultad para consultar el historial de asistencia de un estudiante o generar reportes por curso o periodo académico.</p>
<p>El proyecto <strong>Sistema de Control de Asistencia en los Laboratorios</strong> busca resolver esta problemática mediante una aplicación que permita registrar y consultar la asistencia de forma digital, rápida y confiable.</p>
<p><strong>¿A quién impacta?</strong></p>
<ul>
<li><strong>Docentes y auxiliares de laboratorio:</strong> quienes actualmente pasan la lista manualmente.</li>
<li><strong>Estudiantes:</strong> quienes necesitan claridad y respaldo sobre su asistencia.</li>
<li><strong>Coordinación académica:</strong> quien requiere reportes consolidados de asistencia.</li>
</ul>
<p><strong>Funcionalidades relevantes que tendrá el sistema:</strong></p>
<ul>
<li>Registro de estudiantes, docentes y laboratorios.</li>
<li>Registro de sesiones de laboratorio (fecha, hora, curso, docente).</li>
<li>Toma de asistencia por sesión (presente, ausente, tarde), mediante escaneo del QR del carné estudiantil desde la vista del docente.</li>
<li>Consulta de historial de asistencia por estudiante o curso.</li>
<li>Justificación de inasistencias por parte del estudiante, con aprobación docente.</li>
<li>Alertas automáticas por bajo porcentaje de asistencia, tanto para el estudiante como para coordinación.</li>
<li>Generación de reportes de asistencia.</li>
</ul>
<hr>
<h2>2. Historias de Usuario</h2>
<p><strong>HU01 — Registrar asistencia</strong></p>
<blockquote>
<p>Como <strong>docente de laboratorio</strong>, quiero <strong>registrar la asistencia de los estudiantes al inicio de la sesión</strong> para <strong>llevar un control confiable sin depender de listas físicas</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>Dado que el docente inició una sesión de laboratorio, cuando selecciona un estudiante de la lista del curso, entonces puede marcarlo como presente, ausente o tarde.</li>
<li>El sistema debe guardar la hora exacta del registro.</li>
<li>No se debe permitir registrar asistencia dos veces para el mismo estudiante en la misma sesión.</li>
</ul>
<p><strong>HU02 — Consultar historial de asistencia</strong></p>
<blockquote>
<p>Como <strong>estudiante</strong>, quiero <strong>consultar mi historial de asistencia a los laboratorios</strong> para <strong>verificar que mis registros sean correctos</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El estudiante puede ver la lista de sesiones a las que fue citado, con su estado de asistencia en cada una.</li>
<li>El sistema muestra el porcentaje de asistencia acumulado en el curso.</li>
</ul>
<p><strong>HU03 — Registrar una nueva sesión de laboratorio</strong></p>
<blockquote>
<p>Como <strong>docente</strong>, quiero <strong>crear una nueva sesión de laboratorio con fecha, hora y curso asociado</strong> para <strong>poder tomar asistencia en ella</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema exige fecha, hora, laboratorio y curso antes de guardar la sesión.</li>
<li>No se permite crear dos sesiones con el mismo laboratorio, fecha y hora simultáneamente.</li>
</ul>
<p><strong>HU04 — Generar reporte de asistencia</strong></p>
<blockquote>
<p>Como <strong>coordinador académico</strong>, quiero <strong>generar un reporte de asistencia por curso y periodo</strong> para <strong>identificar estudiantes con baja asistencia</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El reporte permite filtrar por curso, docente y rango de fechas.</li>
<li>El reporte puede exportarse (por ejemplo, en PDF o Excel).</li>
</ul>
<p><strong>HU05 — Gestionar estudiantes</strong></p>
<blockquote>
<p>Como <strong>administrador del sistema</strong>, quiero <strong>registrar, editar o eliminar estudiantes</strong> para <strong>mantener actualizada la base de datos académica</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema valida que el código de estudiante sea único.</li>
<li>No se puede eliminar un estudiante con registros de asistencia asociados (solo inactivar).</li>
</ul>
<p><strong>HU06 — Recibir alerta de riesgo por baja asistencia</strong></p>
<blockquote>
<p>Como <strong>estudiante</strong>, quiero <strong>recibir una notificación cuando mi porcentaje de asistencia se acerque al umbral mínimo (75%)</strong> para <strong>poder reaccionar antes de perder la materia por faltas</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema calcula el porcentaje automáticamente después de cada sesión registrada.</li>
<li>Si el porcentaje cae por debajo del 80% (umbral de alerta temprana), se genera una notificación visible al estudiante (correo o dentro de la plataforma).</li>
<li>La notificación indica cuántas faltas más el estudiante puede permitirse antes de quedar en riesgo de reprobar por inasistencia.</li>
</ul>
<p><strong>HU07 — Justificar una inasistencia</strong></p>
<blockquote>
<p>Como <strong>estudiante</strong>, quiero <strong>adjuntar un soporte (incapacidad médica, excusa académica) a una sesión donde falté</strong> para <strong>que mi ausencia no cuente en contra de mi porcentaje si es aprobada</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El estudiante puede subir un archivo (PDF/imagen) asociado a una sesión específica dentro de un plazo máximo (ej. 3 días hábiles).</li>
<li>La justificación queda en estado "pendiente" hasta que el docente o coordinación la apruebe o rechace.</li>
<li>Si se aprueba, el estado de esa sesión cambia de "ausente" a "justificado" y no afecta el cálculo de asistencia mínima.</li>
</ul>
<p><strong>HU08 — Corregir un registro de asistencia erróneo</strong></p>
<blockquote>
<p>Como <strong>docente</strong>, quiero <strong>poder editar el estado de asistencia de un estudiante después de cerrada la sesión</strong> para <strong>corregir errores de digitación sin tener que anular toda la sesión</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>La edición solo es posible dentro de una ventana de tiempo definida (ej. 48 horas después de cerrada la sesión).</li>
<li>Todo cambio queda registrado en un historial de auditoría (quién cambió, cuándo, de qué estado a qué estado).</li>
<li>El estudiante puede ver que su registro fue modificado (transparencia).</li>
</ul>
<p><strong>HU09 — Configurar laboratorios y horarios disponibles</strong></p>
<blockquote>
<p>Como <strong>administrador del sistema</strong>, quiero <strong>registrar los laboratorios existentes con su capacidad y horarios disponibles</strong> para <strong>evitar que se agenden sesiones en espacios ya ocupados o inexistentes</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema valida que no se cree una sesión en un laboratorio fuera de su horario de disponibilidad.</li>
<li>Se puede marcar un laboratorio como "en mantenimiento" para bloquear temporalmente su uso.</li>
<li>El número de estudiantes citados no puede superar la capacidad registrada del laboratorio.</li>
</ul>
<p><strong>HU10 — Recibir alertas automáticas de estudiantes en riesgo</strong></p>
<blockquote>
<p>Como <strong>coordinador académico</strong>, quiero <strong>recibir un resumen automático (semanal o mensual) de estudiantes por debajo del umbral de asistencia</strong> para <strong>intervenir a tiempo sin tener que generar el reporte manualmente cada vez</strong>.</p>
</blockquote>
<p><em>Criterios de aceptación:</em></p>
<ul>
<li>El sistema envía el resumen sin que el coordinador tenga que solicitarlo cada vez.</li>
<li>El resumen incluye estudiante, curso, docente y porcentaje actual.</li>
<li>Se puede configurar la frecuencia del envío (semanal/mensual) y el umbral que dispara la inclusión en el resumen.</li>
</ul>
<hr>
<h2>3. Requerimientos No Funcionales</h2>
<p>Clasificados por atributo de calidad (ISO/IEC 25010) y ordenados por prioridad:</p>

# | Requerimiento no funcional | Atributo de calidad | Prioridad
-- | -- | -- | --
RNF01 | El sistema debe responder a consultas de asistencia en menos de 2 segundos | Eficiencia / Rendimiento | Alta
RNF02 | Los datos de asistencia no deben perderse ante fallos del sistema (respaldo periódico) | Fiabilidad | Alta
RNF03 | Solo usuarios autenticados (docentes, administradores) pueden registrar asistencia | Seguridad | Alta
RNF04 | La interfaz debe ser comprensible para un docente sin conocimientos técnicos, sin necesidad de capacitación extensa | Usabilidad | Media
RNF05 | El sistema debe poder soportar el crecimiento en número de estudiantes y laboratorios sin degradar el rendimiento | Escalabilidad | Media
RNF06 | El código debe estar modularizado para facilitar el mantenimiento y la incorporación de nuevas funcionalidades | Mantenibilidad | Media
RNF07 | El sistema debe ser compatible con navegadores modernos (Chrome, Firefox, Edge) | Portabilidad | Baja
RNF08 | Toda edición a un registro de asistencia ya guardado debe quedar auditada (usuario, fecha, valor anterior y nuevo) | Trazabilidad / Seguridad | Alta


<hr>
<h2>5. Interacción con Stakeholders</h2>
<p>Durante esta etapa se socializaron los requerimientos preliminares con los interesados del proyecto (docente del curso en representación del cliente, y/o auxiliares de laboratorio como usuarios finales).</p>
<p><strong>Ejemplo de observaciones recogidas y ajustes derivados:</strong></p>
<ul>
<li>Observación: "Se debe distinguir entre llegada tarde y ausencia total, no solo presente/ausente." → Ajuste: se agregó el estado "tarde" en las historias de usuario y el modelo de datos.</li>
<li>Observación: "Los reportes deben poder filtrarse por docente, no solo por curso." → Ajuste: se incluyó el filtro por docente en HU04.</li>
<li>Observación: "Debe quedar registrada la hora exacta de la asistencia para evitar disputas." → Ajuste: se añadió el campo <code>horaRegistro</code> en la entidad Asistencia.</li>
<li>Observación (perspectiva estudiante): "Si tengo una incapacidad médica, no debería contar como falta." → Ajuste: se agregó HU07 (justificación de inasistencias) con estado "justificado".</li>
<li>Observación (perspectiva estudiante): "Quiero enterarme antes de quedar en riesgo de perder la materia, no después." → Ajuste: se agregó HU06 (alerta temprana de asistencia).</li>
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
</ul></body></html><!--EndFragment-->
</body>
</html>