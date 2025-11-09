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

 *# 2.2 Funciones del producto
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


*2.3 Clases y característi
cas de usuario
Administrador: gestiona turnos, usuarios y configuraciones.
Cliente: agenda y consulta sus turnos.
Los usuarios deben tener conocimientos básicos de manejo de computadoras*

*#2.4 Entorno operativo
Lenguaje: Python 3.12+
Sistema operativo: Windows 10 o superior
Dependencias: Tkinter, SQLite

*2.5# Restricciones de diseño e implementación
El sistema debe estar escrito exclusivamente en Python y utilizar SQLite3. No requiere conexión a internet. Debe cumplir las normas de codificación PEP8.*

*#2.6 Documentación del usuario
Se entregarán un manual de usuario, una guía técnica y una ayuda en línea en versiones futuras.*

*#2.7 Suposiciones y dependencias
Se asume que el equipo donde se ejecute el sistema tiene instalado Python 3. En versiones futuras se podrá integrar con servicios web o APIs externas.*