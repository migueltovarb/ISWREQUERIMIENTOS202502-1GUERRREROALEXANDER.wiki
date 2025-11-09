### 3.1INTERFACES DE USUARIO 
La interfaz de usuario del sistema de agendamiento de turnos será un componente fundamental para garantizar la interacción fluida y amigable entre el usuario y la aplicación.
Para garantizar el uso adecuado y la comprensión del sistema, se incluirán los siguientes documentos:
Manual de usuario:
Contendrá instrucciones paso a paso sobre el registro, inicio de sesión, solicitud y cancelación de turnos.
Incluye ejemplos gráficos de las ventanas principales y mensajes del sistema.

Guía técnica:
Dirigida a desarrolladores o docentes que deseen revisar el código.
Contendrá información sobre la estructura de carpetas, dependencias, diagramas de clases y base de datos.

Ayuda en línea:
Se integrará en versiones futuras dentro de la interfaz del sistema, accesible mediante un botón
 El sistema contará con varias ventanas que permitirán acceder a las diferentes funcionalidades de manera organizada e intuitiva:

Pantalla de inicio de sesión: esta interfaz permitirá al usuario autenticarse en el sistema mediante credenciales válidas (nombre de usuario y contraseña). Se incluirán mensajes de error para credenciales incorrectas, recordatorios de contraseña y validaciones para evitar campos vacíos. Esta pantalla servirá como punto de control de seguridad, evitando el acceso no autorizado.

Menú principal: una vez autenticado, el usuario accederá al menú principal, donde se mostrarán las opciones más relevantes, como Registrar turno, Ver agenda, Modificar turno, Eliminar turno, Configuración y Cerrar sesión. El menú será accesible mediante botones claramente identificados con texto y color.

Formulario de registro de turnos: aquí el usuario podrá ingresar la información necesaria para agendar una cita. Los campos incluirán: nombre del cliente, número de documento, fecha, hora, tipo de servicio y observaciones adicionales. Además, se implementarán controles de validación de formato para la fecha y hora, evitando errores humanos y garantizando la integridad de los datos ingresados.

Lista de turnos registrados: esta sección mostrará en una tabla los turnos existentes, organizados cronológicamente. Desde esta vista, el usuario podrá realizar acciones sobre los registros (modificar, eliminar o buscar un turno específico). Se incorporará una barra de búsqueda y filtros por fecha o nombre del cliente para facilitar la consulta.

Ventanas emergentes: el sistema mostrará cuadros de diálogo para confirmar acciones importantes, como eliminar un turno o cerrar la sesión, además de notificaciones informativas o de error.

En cuanto al diseño visual, la interfaz empleará colores suaves y equilibrados (tonos pastel o neutros), con una tipografía clara y moderna que facilite la lectura prolongada

<img width="492" height="426" alt="image" src="https://github.com/user-attachments/assets/40dce377-1864-45a4-a5da-9585e9697c33" />

<img width="433" height="490" alt="image" src="https://github.com/user-attachments/assets/dc5a5df5-87ea-4291-8ffb-7dbf1ee519d8" />


### 3.2 Interfaces de hardware

El sistema está diseñado para ser ligero y funcional, por lo que no requiere de componentes de hardware especializados ni de alto rendimiento. Podrá ejecutarse correctamente en la mayoría de los equipos de cómputo personales utilizados en entornos educativos o comerciales.

Las especificaciones mínimas recomendadas son las siguientes:

* Procesador: Intel o AMD de doble núcleo o superior (1.8 GHz o más).

* Memoria RAM: 4 GB mínimos, aunque se recomienda 8 GB para un desempeño más fluido, especialmente si se ejecutan otras aplicaciones simultáneamente.

* Espacio en disco: mínimo 200 MB de espacio libre para la instalación del programa, la base de datos y los archivos temporales.

* Sistema operativo: Windows 10 o superior, Linux o macOS con Python 3.10 o posterior.

* Resolución de pantalla: al menos 1280x720 píxeles, con soporte para 32 bits de color.

### 3.3 Interfaces de software

El sistema está desarrollado íntegramente en Python, utilizando una arquitectura modular que facilita la lectura, mantenimiento y ampliación del código.
Su base de datos se implementará en SQLite3, un sistema de gestión de bases de datos relacional ligero, sin necesidad de servidor, ideal para proyectos locales o de escritorio.
Las principales dependencias y componentes del sistema son:

* Python : lenguaje principal de programación.
* Tkinter: para el desarrollo de la interfaz gráfica (ventanas, botones, formularios, tablas, etc.).
* SQLite: para el almacenamiento de la información en una base de datos local (archivos .db).

A futuro, el sistema podrá ampliarse para conectarse con APIs REST que permitan almacenar la información en la nube o integrarse con aplicaciones móviles. También se prevé la posibilidad de exportar los datos a archivos Excel o PDF para generar reportes de turnos o estadísticas de uso


### 3.4 Interfaces de comunicaciones (versión conectada a Internet)

El Sistema de Agendamiento de Turnos está diseñado para operar en un entorno conectado a Internet, lo que permite que los datos se sincronicen en tiempo real entre los distintos usuarios y dispositivos autorizados. Esta capacidad de comunicación en línea mejora significativamente la flexibilidad, la eficiencia y la accesibilidad del sistema, garantizando que los turnos agendados, modificados o cancelados estén siempre actualizados en todos los puntos de acceso.

Conectividad general:

El sistema requiere conexión a Internet para su funcionamiento, ya que interactúa con una base de datos alojada en la nube o un servidor remoto donde se almacena toda la información relacionada con los turnos, los usuarios y los registros históricos.
La aplicación cliente (desarrollada en Python) se comunica con estos servicios a través de protocolos seguros de red que garantizan la integridad y la confidencialidad de los datos.
Sincronización y almacenamiento en la nube:

Toda la información de los turnos se almacena en una base de datos remota, la cual puede estar implementada en servicios como Firebase, AWS o MySQL Cloud. Esta infraestructura facilita la sincronización automática entre los distintos usuarios del sistema (por ejemplo, recepcionistas, administradores o clientes), evitando conflictos de datos y permitiendo acceso simultáneo.

El sistema maneja una cola de peticiones internas que garantiza que las operaciones se ejecuten correctamente incluso si hay pérdida temporal de conexión, reintentando los envíos cuando la red se restablece.

Notificaciones y servicios externos:

El sistema puede interactuar con servicios externos de mensajería y comunicación para mejorar la experiencia del usuario. Entre ellos se contemplan:

Correo electrónico: envío automático de confirmaciones, cancelaciones o recordatorios de citas.

WhatsApp Business API: integración para notificaciones inmediatas de recordatorio o confirmación de turnos.

SMS: opción para notificar a clientes que no utilizan aplicaciones de mensajería.

Estas comunicaciones ayudan a mantener una relación directa y eficiente con los usuarios finales, reduciendo ausencias y mejorando la organización general del sistema.

Seguridad y protección de datos:

Para garantizar la seguridad de las comunicaciones, el sistema utiliza mecanismos de:

Cifrado de datos en tránsito mediante protocolos SSL/TLS.

Autenticación basada en tokens (JWT) para usuarios registrados.

Validación de identidad mediante contraseñas seguras y registros únicos por correo electrónico.

Control de acceso con roles y permisos específicos (administrador, usuario básico, cliente).

De esta manera, se evita el acceso no autorizado a los datos sensibles y se cumple con buenas prácticas de seguridad informática.

Modelo de arquitectura de comunicación:

El sistema sigue un modelo cliente-servidor, donde:

El cliente (aplicación local de escritorio en Python) envía solicitudes a través de Internet.

El servidor web (hospedado en la nube) procesa la solicitud, accede a la base de datos y devuelve la respuesta en formato JSON o XML.

En futuras versiones, podrá añadirse una interfaz web o móvil conectada al mismo backend.