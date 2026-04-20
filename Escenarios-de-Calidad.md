## EC001 – Autenticación segura

| Campo | Descripción |
|-------------|----------------|
| ID | EC001 |
| Fuente | Usuario / Funcionario |
| Estímulo | Intento de inicio de sesión |
| Artefacto | Módulo de autenticación |
| Ambiente | Operación normal |
| Respuesta | Validar credenciales y autenticar el acceso según el rol |
| Medida | 95% de autenticaciones exitosas en < 2 segundos |

## EC002 – Registro offline de mediciones

| Campo | Descripción |
|-------------|----------------|
| ID | EC002 |
| Fuente | Funcionario |
| Estímulo | Registrar lectura sin conexión a internet |
| Artefacto | Aplicación móvil |
| Ambiente | Sin conectividad |
| Respuesta | Guardar la medición localmente para sincronización posterior |
| Medida | 100% de registros almacenados sin pérdida de datos |

## EC003 – Sincronización automática

| Campo | Descripción |
|-------------|----------------|
| ID | EC003 |
| Fuente | Sistema |
| Estímulo | Recuperación de conexión a internet |
| Artefacto | Aplicación móvil / Servidor |
| Ambiente | Cambio de offline a online |
| Respuesta | Sincronizar automáticamente la información pendiente |
| Medida | Sincronización completada en < 30 segundos |

## EC004 – Generación rápida de facturas

| Campo | Descripción |
|-------------|----------------|
| ID | EC004 |
| Fuente | Funcionario |
| Estímulo | Registro de una nueva medición |
| Artefacto | Módulo de facturación |
| Ambiente | Operación normal |
| Respuesta | Generar factura automáticamente |
| Medida | Factura generada en < 5 segundos |

## EC005 – Disponibilidad del sistema

| Campo | Descripción |
|-------------|----------------|
| ID | EC005 |
| Fuente | Usuario |
| Estímulo | Acceso a la plataforma |
| Artefacto | Sistema web |
| Ambiente | Operación continua |
| Respuesta | Permitir acceso al sistema sin interrupciones |
| Medida | Disponibilidad mínima del 99% mensual |

## EC006 – Seguridad de datos

| Campo | Descripción |
|-------------|----------------|
| ID | EC006 |
| Fuente | Sistema |
| Estímulo | Almacenamiento de información sensible |
| Artefacto | Base de datos |
| Ambiente | Operación normal |
| Respuesta | Cifrar datos personales y financieros |
| Medida | 100% de datos sensibles protegidos |

## EC007 – Envío de notificaciones

| Campo | Descripción |
|-------------|----------------|
| ID | EC007 |
| Fuente | Sistema |
| Estímulo | Generación de factura |
| Artefacto | Módulo de notificaciones |
| Ambiente | Operación normal |
| Respuesta | Enviar mensaje por WhatsApp o SMS |
| Medida | Notificación entregada en < 1 minuto |

## EC008 – Detección de consumo anómalo

| Campo | Descripción |
|-------------|----------------|
| ID | EC008 |
| Fuente | Sistema IA |
| Estímulo | Variación anormal del consumo |
| Artefacto | Módulo de inteligencia artificial |
| Ambiente | Operación normal |
| Respuesta | Generar observación automática |
| Medida | Precisión mínima del 90% |

## EC009 – Consulta de historial

| Campo | Descripción |
|-------------|----------------|
| ID | EC009 |
| Fuente | Usuario |
| Estímulo | Solicitud de historial |
| Artefacto | Panel de usuario |
| Ambiente | Operación normal |
| Respuesta | Mostrar historial de consumo y facturación |
| Medida | Carga de información en < 3 segundos |

## EC010 – Recuperación ante fallos

| Campo | Descripción |
|-------------|----------------|
| ID | EC010 |
| Fuente | Sistema |
| Estímulo | Fallo inesperado del servidor |
| Artefacto | Infraestructura en la nube |
| Ambiente | Error crítico |
| Respuesta | Restaurar servicio automáticamente |
| Medida | Recuperación en < 15 minutos |

## EC011 – Escalabilidad del sistema

| Campo | Descripción |
|-------------|----------------|
| ID | EC011 |
| Fuente | Administrador |
| Estímulo | Incremento de usuarios |
| Artefacto | Plataforma |
| Ambiente | Alta demanda |
| Respuesta | Mantener funcionamiento estable |
| Medida | Soportar 5000 usuarios concurrentes |

## EC012 – Integración con PSE

| Campo | Descripción |
|-------------|----------------|
| ID | EC012 |
| Fuente | Usuario |
| Estímulo | Realizar pago online |
| Artefacto | Pasarela PSE |
| Ambiente | Operación normal |
| Respuesta | Procesar y confirmar el pago |
| Medida | Confirmación en < 30 segundos |

## EC013 – Monitoreo del tanque

| Campo | Descripción |
|-------------|----------------|
| ID | EC013 |
| Fuente | Sensor |
| Estímulo | Cambio en nivel o presión |
| Artefacto | Módulo de monitoreo |
| Ambiente | Operación normal |
| Respuesta | Actualizar datos en tiempo real |
| Medida | Actualización en < 10 segundos |

## EC014 – Alertas críticas

| Campo | Descripción |
|-------------|----------------|
| ID | EC014 |
| Fuente | Sistema |
| Estímulo | Nivel crítico del tanque |
| Artefacto | Módulo de alertas |
| Ambiente | Emergencia |
| Respuesta | Notificar inmediatamente a funcionarios |
| Medida | Alerta enviada en < 30 segundos |

## EC015 – Impresión móvil

| Campo | Descripción |
|-------------|----------------|
| ID | EC015 |
| Fuente | Funcionario |
| Estímulo | Solicitar impresión |
| Artefacto | Aplicación móvil + impresora térmica |
| Ambiente | Operación en campo |
| Respuesta | Imprimir factura correctamente |
| Medida | 95% de impresiones exitosas |