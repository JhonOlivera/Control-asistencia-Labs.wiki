# Gestión de Riesgos
 
Riesgos identificados para el **Sistema de Control de Asistencia en los Laboratorios**. Cada riesgo se clasifica por categoría, se ubica en la matriz de probabilidad e impacto para obtener su nivel, y tiene una estrategia (evitar, mitigar, transferir o aceptar) con acciones concretas. Se revisa en cada avance.
 
## 1. Matriz de probabilidad e impacto
 
**Probabilidad de que ocurra:** Casi seguro · Muy probable · Posible · Poco probable · Raro.
**Impacto si ocurre:** Insignificante · Menor · Moderado · Mayor · Catastrófico.
 
| Probabilidad \ Impacto | Insignif. | Menor | Moderado | Mayor | Catastróf. |
|---|---|---|---|---|---|
| **Casi seguro** | Medio | Medio | Alto | Muy alto | Muy alto |
| **Muy probable** | Medio | Medio | Alto | Alto | Muy alto |
| **Posible** | Bajo | Medio | Medio | Alto | Alto |
| **Poco probable** | Bajo | Bajo | Medio | Medio | Alto |
| **Raro** | Bajo | Bajo | Medio | Medio | Medio |
 
**Categorías:** técnico, cronograma, alcance, personas, negocio, reputación y legal.
**Estrategias:** *evitar* (eliminar la causa), *mitigar* (reducir probabilidad o impacto), *transferir* (pasar el riesgo a un tercero) y *aceptar* (asumirlo y tener un plan).
 
## 2. Registro de riesgos (ordenado por nivel)
 
| Riesgo | Categoría | Probabilidad | Impacto | Nivel (P × I) | Estrategia y acciones |
|--------|-----------|--------------|---------|---------------|-----------------------|
| **R3.** El servidor de producción gratuito (Render) bloquea el correo saliente por SMTP en el sistema desplegado. | Técnico | Casi seguro | Mayor | **Muy alto** | **MITIGAR.** El envío en producción se hace con la API de Brevo, que no depende del puerto SMTP; el SMTP de Gmail queda solo como respaldo para el entorno local. *Estado: mitigado.* |
| **R14.** El plan gratuito de MySQL en Aiven se retira el 21 de diciembre de 2026: se perdería la base de datos si no se migra antes de esa fecha. | Técnico | Casi seguro | Mayor | **Muy alto** | **MITIGAR.** Migrar a otro plan de Aiven o a otro proveedor después de la entrega, antes del 21 de diciembre de 2026. *Estado: abierto.* |
| **R1.** La base de datos gratuita (Aiven) se apaga por inactividad y la aplicación queda sin datos. | Técnico | Posible | Mayor | **Alto** | **MITIGAR.** Verificar que esté en estado Running antes de cada demostración; variables de entorno documentadas para reconectar; si se apaga, encenderla desde el panel de Aiven y reiniciar el backend. *Estado: controlado.* |
| **R4.** Exposición de credenciales (base de datos, Google OAuth, correo, JWT) en el repositorio o en el historial. | Técnico | Posible | Mayor | **Alto** | **EVITAR y MITIGAR.** Ningún secreto en el repositorio (todo por variables de entorno); .gitignore revisado; auditoría del historial sin hallazgos; si hay sospecha de filtración, rotar contraseña de la BD, secreto de OAuth, contraseña de aplicación de Gmail y secreto JWT. *Estado: controlado.* |
| **R6.** Gestión del alcance: HU06, HU07 y HU08 quedan como mejoras futuras; HU10 y HU13 se retiraron por decisión del equipo (HU10 duplicaba HU06; HU13, la automatización de apertura y cierre de sesiones, era una automatización fuera de lo esencial). | Alcance | Casi seguro | Moderado | **Alto** | **ACEPTAR con control.** Priorizar las HU por valor; congelar el alcance antes de cada entrega; declarar las mejoras futuras y las HU retiradas en la Wiki; entregar el núcleo funcional (login, sesiones, asistencia por enlace, laboratorios, estudiantes, grupos). *Estado: aceptado.* |
| **R7.** Disponibilidad desigual de los integrantes en las semanas de entrega (viajes, cruces con otras materias). | Personas | Muy probable | Moderado | **Alto** | **MITIGAR.** Repartir tareas por historia y por documento; rama principal protegida (PR + 1 aprobación) para que todos revisen; el integrante disponible cubre y los demás revisan en cuanto puedan; cada integrante debe poder explicar el proyecto completo. *Estado: abierto.* |
| **R8.** Un cambio de última hora rompe el prototipo antes de la entrega. | Cronograma | Posible | Mayor | **Alto** | **EVITAR y MITIGAR.** Congelar el código el jueves 19 de noviembre de 2026; entrega el sábado 21; ningún commit después del domingo 22 de noviembre a las 23:59:59, porque la entrega tardía o un commit posterior se califica con 0.0; todo cambio por PR con revisión; pruebas unitarias en los servicios; verificar en vivo el despliegue; si algo falla, revertir el merge desde GitHub. *Estado: controlado.* |
| **R13.** Los correos a cuentas @estudiantesunibague.edu.co no llegan por filtrado de la universidad, aunque Brevo los entrega correctamente. | Técnico | Muy probable | Mayor | **Alto** | **MITIGAR y ACEPTAR.** Documentarlo como limitación conocida; usar correos personales mientras tanto; a futuro, dominio propio con SPF/DKIM o lista de permitidos acordada con TI de la universidad. *Estado: abierto (aceptado).* |
| **R16.** Dependencia de un único proveedor de correo (Brevo): límite de 300 correos diarios en el plan gratuito y posibles caídas o cambios de API. | Técnico | Poco probable | Mayor | **Alto** | **MITIGAR.** SMTP de Gmail como respaldo en el entorno local; revisar periódicamente el límite diario de envíos. *Estado: abierto.* |
| **R2.** Arranque en frío del backend: Render gratuito duerme tras ~15 min y tarda ~90 s en responder. | Técnico | Casi seguro | Menor | **Medio** | **MITIGAR.** Abrir la URL del backend unos minutos antes de presentar; si no despierta, demostrar en el entorno local (IntelliJ + npm start). *Estado: controlado.* |
| **R5.** Mal entendimiento del problema (foco en el docente en lugar del laboratorio), como se observó en el corte 1. | Alcance | Poco probable | Mayor | **Medio** | **MITIGAR.** Contexto e historias de usuario reescritos con el laboratorio y el administrador como centro; diagramas actualizados; validar el entendimiento con el cliente (profesor) antes de cada avance. *Estado: mitigado.* |
| **R9.** Uso indebido de los enlaces de asistencia (reenvío a otra persona). | Técnico | Posible | Moderado | **Medio** | **MITIGAR.** Token único, de un solo uso y con vencimiento; válido solo mientras la sesión está abierta; el administrador puede revisar el historial y corregir. Pendiente: corrección con auditoría (HU08). *Estado: parcial.* |
| **R10.** Cambios de grupo de los estudiantes en la primera semana del semestre: un estudiante sigue apareciendo en el curso anterior. | Alcance | Muy probable | Menor | **Medio** | **ACEPTAR y MITIGAR.** Solo reciben enlace los estudiantes activos matriculados en el curso; inactivar conserva el historial de asistencia. La matrícula y desmatrícula desde la interfaz queda como siguiente iteración. *Estado: parcial.* |
| **R11.** Falla o cambio en el inicio de sesión con Google (OAuth) o en sus URLs de redirección. | Técnico | Raro | Mayor | **Medio** | **MITIGAR.** URLs configuradas por variables de entorno; flujo probado en producción; si falla, usar la demostración local con el cliente OAuth ya configurado. *Estado: controlado.* |
| **R12.** Tratamiento de datos personales de estudiantes (nombre, correo, código, asistencia) sin una política de privacidad definida (Ley 1581 de 2012, habeas data). | Legal | Posible | Moderado | **Medio** | **MITIGAR.** Guardar solo los datos necesarios; acceso al panel solo con inicio de sesión; los enlaces solo contienen un token, no datos personales; definir con la universidad la política de tratamiento antes de un uso real. *Estado: abierto.* |
| **R15.** Sin control de acceso por rol: Administrador y Docente comparten los mismos permisos; un docente podría ejecutar acciones reservadas al administrador. | Técnico | Poco probable | Moderado | **Medio** | **ACEPTAR y MITIGAR.** Solo entran usuarios con correo institucional registrado; el control de acceso por rol queda como mejora futura. *Estado: aceptado.* |
| **R17.** Zona horaria del servidor: Render usa UTC por defecto y el registro de asistencia depende de la hora exacta. | Técnico | Poco probable | Menor | **Bajo** | **MITIGAR.** Variable de entorno `TZ=America/Bogota` configurada en el backend. *Estado: mitigado.* |
 
## 3. Seguimiento
 
- Los riesgos con estado **abierto** o **parcial** se revisan en la planeación del siguiente avance.
- Cuando un riesgo se materializa, se registra aquí con la fecha y la acción tomada.
- El nivel se recalcula con la matriz cuando cambian la probabilidad o el impacto.