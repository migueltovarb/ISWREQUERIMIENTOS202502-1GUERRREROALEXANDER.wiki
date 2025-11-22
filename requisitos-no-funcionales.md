| **ID**        | EC-RNF001 |
|---------------|-----------|
| **Fuente**    | Usuario general |
| **Estímulo**  | Acceso simultáneo de múltiples usuarios |
| **Artefacto** | Sistema |
| **Ambiente**  | Operación normal |
| **Respuesta** | El sistema procesa solicitudes concurrentes sin degradación notable |
| **Medida de la Respuesta** | Soporta mínimo 100 usuarios concurrentes |

| **ID**        | EC-RNF002 |
|---------------|-----------|
| **Fuente**    | Usuario general |
| **Estímulo**  | Ejecución de acciones (iniciar sesión, reservar, consultar turnos) |
| **Artefacto** | Sistema |
| **Ambiente**  | Carga normal |
| **Respuesta** | Procesamiento de la acción solicitada |
| **Medida de la Respuesta** | Tiempo < 3 segundos |

| **ID**        | EC-RNF003 |
|---------------|-----------|
| **Fuente**    | Administrador / Políticas institucionales |
| **Estímulo**  | Almacenamiento de datos sensibles |
| **Artefacto** | Base de datos |
| **Ambiente**  | Operación normal |
| **Respuesta** | Datos encriptados de forma segura |
| **Medida de la Respuesta** | Uso de bcrypt o SHA-256 |

| **ID**        | EC-RNF004 |
|---------------|-----------|
| **Fuente**    | Institución / Usuarios |
| **Estímulo**  | Acceso continuo durante periodos académicos |
| **Artefacto** | Sistema |
| **Ambiente**  | Operación académica |
| **Respuesta** | Sistema disponible |
| **Medida de la Respuesta** | ≥ 99% de disponibilidad |

| **ID**        | EC-RNF005 |
|---------------|-----------|
| **Fuente**    | Administrador |
| **Estímulo**  | Adición de laboratorios, equipos o usuarios |
| **Artefacto** | Arquitectura del sistema |
| **Ambiente**  | Operación normal |
| **Respuesta** | Integración sin disminuir rendimiento |
| **Medida de la Respuesta** | Escala sin degradación |

| **ID**        | EC-RNF006 |
|---------------|-----------|
| **Fuente**    | Usuario final |
| **Estímulo**  | Acceso desde distintos dispositivos |
| **Artefacto** | Interfaz de usuario |
| **Ambiente**  | PC, tablet o móvil |
| **Respuesta** | Adaptación automática de la interfaz |
| **Medida de la Respuesta** | Diseño responsive consistente |

| **ID**        | EC-RNF007 |
|---------------|-----------|
| **Fuente**    | Usuario autenticado |
| **Estímulo**  | Solicitud de acceso a funciones |
| **Artefacto** | Módulo de autenticación |
| **Ambiente**  | Operación normal |
| **Respuesta** | Validación de permisos según perfil |
| **Medida de la Respuesta** | Restricciones correctas por rol |

| **ID**        | EC-RNF008 |
|---------------|-----------|
| **Fuente**    | Administrador |
| **Estímulo**  | Acción crítica del usuario |
| **Artefacto** | Módulo de auditoría |
| **Ambiente**  | Operación normal |
| **Respuesta** | Registro de la acción en el log |
| **Medida de la Respuesta** | Log generado en tiempo real |

| **ID**        | EC-RNF009 |
|---------------|-----------|
| **Fuente**    | Institución / Ley nacional |
| **Estímulo**  | Manejo de datos personales |
| **Artefacto** | Sistema |
| **Ambiente**  | Operación institucional |
| **Respuesta** | Protección correcta de los datos |
| **Medida de la Respuesta** | Cumplimiento de normativa vigente |

| **ID**        | EC-RNF010 |
|---------------|-----------|
| **Fuente**    | Equipo técnico |
| **Estímulo**  | Mantenimiento o actualización |
| **Artefacto** | Código fuente y arquitectura |
| **Ambiente**  | Mantenimiento técnico |
| **Respuesta** | Documentación clara y completa |
| **Medida de la Respuesta** | Facilita mantenimiento y evolución |

| **ID**        | EC-RNF011 |
|---------------|-----------|
| **Fuente**    | Administrador |
| **Estímulo**  | Riesgo de pérdida de datos |
| **Artefacto** | Base de datos |
| **Ambiente**  | Operación diaria |
| **Respuesta** | Generación automática del respaldo |
| **Medida de la Respuesta** | Backup diario asegurado |
