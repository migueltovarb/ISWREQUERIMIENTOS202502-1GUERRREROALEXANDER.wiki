### *# 2.1 Perspectiva del producto
 El Sistema de Asignación de Turnos (SAT) es una aplicación independiente desarrollada en el lenguaje de programación Python, cuyo propósito es gestionar la reserva, administración y visualización de turnos de forma sencilla y eficiente
El sistema está pensado como una herramienta que permita a usuarios y administradores optimizar el proceso de asignación de citas o atenciones, reduciendo errores humanos y tiempos de espera
 El diseño del sistema sigue una arquitectura modular, dividida en tres componentes principales

Módulo de gestión de usuarios
Encargado del registro, autenticación e identificación de los usuarios. Administra roles (administrador y cliente) y controla el acceso a las funciones del sistema

Módulo de gestión de turnos:
Permite crear, modificar o eliminar turnos, asegurando que no existan colisiones de horario. El sistema verifica la disponibilidad y valida los datos antes de registrar un nuevo turno

Módulo de visualización de agenda
Muestra los turnos programados en formato de calendario o lista. Incluye opciones para filtrar por usuario, fecha o estado (pendiente, atendido, cancelado.

###  2.2 Funciones del producto
El Sistema de Asignación de Turnos (SAT) tiene como objetivo automatizar el proceso de reserva y control de citas, reemplazando el registro manual en hojas de cálculo o agendas de papel.
Las principales funciones que ofrece son las siguientes:

**Registrar usuarios:**
Permite que nuevos usuarios se den de alta en el sistema, ingresando su nombre, correo electrónico y una contraseña.
En el caso del administrador, la cuenta se crea directamente desde la base de datos o una pantalla especial de configuración.

**Iniciar sesión:**
Valida las credenciales ingresadas y permite el acceso a las funciones correspondientes al rol del usuario.
En caso de error, se muestran mensajes claros para guiar la corrección.

**Crear, modificar o eliminar turnos:**
El usuario o el administrador puede seleccionar una fecha y hora disponibles para registrar un turno.
El sistema impide que dos turnos ocupen la misma franja horaria (colisión). También se pueden reprogramar o eliminar citas fácilmente.

**Mostrar los turnos programados:**
Permite visualizar los turnos activos y pasados mediante una lista o calendario.
Los usuarios pueden ver sus citas, mientras que el administrador puede ver todas las citas registradas en el sistema.

**Evitar colisiones de horario:**
Antes de registrar un nuevo turno, el sistema valida que la franja horaria no esté ocupada, garantizando la integridad de la agenda.

**Generar reportes o listados:**
Permite obtener listados de citas por fecha, usuario o estado, que pueden exportarse o imprimirse para control administrativo

<img width="449" height="439" alt="image" src="https://github.com/user-attachments/assets/4b4e4074-63e2-4e77-a460-beff59f6c57d" />


### 2.3 Clases y característiCas de usuario
El sistema contempla dos tipos principales de usuarios, cada uno con diferentes responsabilidades y permisos dentro de la aplicación:
Administrador
Tiene acceso completo al sistema.
Puede gestionar usuarios, crear cuentas nuevas o modificar las existentes.
Es responsable de definir horarios disponibles y configurar los parámetros del sistema (por ejemplo, duración de los turnos o límites diarios).
Puede consultar, editar y eliminar turnos, así como generar reportes de actividad.
Tiene acceso al módulo de configuración y mantenimiento de la base de datos.
Cliente o usuario estándar
Puede registrarse en el sistema e iniciar sesión con sus credenciales personales.
Puede agendar un turno seleccionando fecha y hora disponibles.
Puede modificar o cancelar sus turnos antes de la fecha programada.
Tiene acceso a su historial de turnos y puede revisar los datos de sus próximas citas.
Características generales de los usuarios
Se asume que los usuarios poseen conocimientos básicos de informática, como manejo de teclado, mouse y navegación en una interfaz gráfica.
No se requiere experiencia previa en programación o administración de bases de datos.
Los usuarios deben mantener la confidencialidad de sus credenciales de acceso.

### 2.4 Entorno operativo
* Lenguaje: Python 
* HTML
* Sistema operativo: Windows 10 o superior
* Dependencias: Tkinter, SQLite

### 2.5 Restricciones de diseño e implementación
El desarrollo del SAT estará limitado por los siguientes factores técnicos y de diseño:

**Lenguaje y herramientas:**
El sistema debe desarrollarse exclusivamente en Python. No se aceptarán partes del código escritas en otros lenguajes.

**Base de datos:**
Solo se permite el uso de SQLite3, sin conexión a bases de datos remotas o servidores externos.

**Interfaz:**
Debe implementarse utilizando Tkinter, evitando frameworks externos que requieran instalación adicional.
Conectividad:
No se utilizará conexión a Internet ni servicios web.

**Normas de programación:**
El código debe cumplir con las normas PEP8 de estilo de Python para mantener legibilidad y calidad.

**Seguridad:**
Las contraseñas de los usuarios deberán almacenarse de forma segura mediante encriptación (hash).

**Rendimiento:**
 La aplicación debe ejecutarse correctamente en equipos con recursos limitados.

**Compatibilidad:**
 Solo se garantiza funcionamiento en equipos con Python 3.12+ y Windows 10 o superior

### 2.6 Documentación del usuario
Para garantizar el uso adecuado y la comprensión del sistema, se incluirán los siguientes documentos:

**Manual de usuario:**
Contendrá instrucciones paso a paso sobre el registro, inicio de sesión, solicitud y cancelación de turnos.
Incluye ejemplos gráficos de las ventanas principales y mensajes del sistema.

**Guía técnica:**
Dirigida a desarrolladores o docentes que deseen revisar el código.
Contendrá información sobre la estructura de carpetas, dependencias, diagramas de clases y base de datos.

**Ayuda en línea:**
Se integrará en versiones futuras dentro de la interfaz del sistema, accesible mediante un botón

### 2.7 Suposiciones y dependencias
Se asume que el equipo donde se ejecute el sistema tiene instalado Python 3. En versiones futuras se podrá integrar con servicios web o APIs externas.*