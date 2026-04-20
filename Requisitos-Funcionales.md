**# **1. Gestión de Usuarios****

## RF01 – Creación de usuarios por funcionarios
El sistema debe permitir únicamente a los funcionarios registrar nuevos usuarios mediante formulario con datos personales.

## RF02 – Restricción de registro
El sistema no debe permitir el auto-registro de usuarios.

## RF03 – Validación de unicidad
El sistema debe evitar duplicados mediante número de identificación.

## RF04 – Edición de usuarios
El sistema debe permitir modificar datos de usuarios.

## RF05 – Desactivación de usuarios
El sistema debe permitir desactivar usuarios sin eliminar su historial.

## RF06 – Gestión de roles
El sistema debe asignar roles (usuario, funcionario, administrador).



# **2. Autenticación y Sesión**

## RF07 – Inicio de sesión de usuarios
El sistema debe permitir a los usuarios iniciar sesión con correo y contraseña.

## RF08 – Inicio de sesión de funcionarios
El sistema debe permitir a los funcionarios iniciar sesión con credenciales.

## RF09 – Cierre de sesión
El sistema debe permitir cerrar sesión manualmente.

## RF10 – Expiración de sesión
El sistema debe cerrar sesión automáticamente por inactividad.

## RF11 – Recuperación de contraseña
El sistema debe permitir recuperar contraseña por correo o SMS.

## RF12 – Persistencia de sesión
El sistema debe mantener la sesión activa hasta cierre o expiración.



# ** 3. Facturación**

## RF13 – Generación automática de facturas
El sistema debe generar facturas mensuales según consumo.

## RF14 – Cálculo de tarifas
El sistema debe calcular valores según tarifas configurables.

## RF15 – Generación manual de facturas
El sistema debe permitir facturación manual en punto físico.

## RF16 – Identificador único de factura
Cada factura debe tener un identificador único.

## RF17 – Consulta de facturas
El sistema debe permitir filtrar por estado.

## RF18 – Actualización de estado
El sistema debe actualizar el estado tras el pago.

## RF19 – Impresión de facturas
El sistema debe imprimir facturas en impresora térmica Bluetooth.

## RF20 – Historial de facturación
El sistema debe almacenar historial completo por usuario.

## RF21 – Validación antifraude
El sistema debe incluir código QR o único en facturas.



# ** 4. Medición de Consumo**

## RF22 – Escaneo de QR
El sistema debe identificar usuarios mediante QR.

## RF23 – Registro de lectura
El sistema debe permitir ingreso de lecturas.

## RF24 – Cálculo de consumo
El sistema debe calcular consumo automáticamente.

## RF25 – Registro offline
El sistema debe permitir registrar datos sin internet.

## RF26 – Sincronización automática
El sistema debe sincronizar datos al recuperar conexión.

## RF27 – Gestión de conflictos
El sistema debe manejar conflictos de datos offline.

## RF28 – Historial de consumo
El sistema debe almacenar consumo mensual y anual.



# ** 5. Pagos**
RF29 – Pago en línea (PSE)
El sistema debe permitir pagos en línea.

## RF30 – Confirmación de pago
El sistema debe validar la transacción automáticamente.

## RF31 – Registro de pagos físicos
El sistema debe registrar pagos manuales.

## RF32 – Comprobante de pago
El sistema debe generar comprobantes digitales.

## RF33 – Asociación pago-factura
El sistema debe vincular pagos con facturas.

## RF34 – Estadísticas de pagos
El sistema debe generar estadísticas por medio de pago.



# **6. Notificaciones y Alertas**

## RF35 – Notificación de facturas
El sistema debe enviar notificaciones por WhatsApp.

## RF36 – Recordatorios de pago
El sistema debe enviar recordatorios antes del vencimiento.

## RF37 – Alertas de mora
El sistema debe notificar facturas vencidas.

## RF38 – Notificaciones por SMS
El sistema debe enviar SMS como respaldo.

## RF39 – Mensajería masiva
El sistema debe permitir envío masivo.

## RF40 – Alertas críticas
El sistema debe alertar fallas, bajo nivel o interrupciones.

# **7. Chatbot e Inteligencia Artificial**

## RF41 – Chatbot en WhatsApp
El sistema debe integrar chatbot.

## RF42 – Respuestas automáticas
El chatbot debe responder consultas.

## RF43 – Flujo conversacional
El chatbot debe tener menú guiado.

## RF44 – Predicción de consumo
El sistema debe generar predicciones.

## RF45 – Detección de anomalías
El sistema debe detectar consumos anormales.

## RF46 – Recomendaciones inteligentes
El sistema debe generar observaciones automáticas.



# **8. Portal Web**

## RF47 – Página principal
El sistema debe mostrar información general.

## RF48 – Información institucional
Debe mostrar misión, cobertura y estado.

## RF49 – Portal de noticias
Debe mostrar noticias.

## RF50 – Gestión de noticias
Debe permitir crear, editar y eliminar.

## RF51 – Publicación programada
Debe permitir programar noticias.

## RF52 – Contenido multimedia
Debe permitir imágenes y documentos.

## RF53 – Acceso a panel
Debe permitir login desde la web.



# **9. Panel de Usuario**

## RF54 – Visualización de facturas
El usuario debe ver sus facturas.

## RF55 – Consulta de consumo
Debe ver historial de consumo.

## RF56 – Descarga de facturas
Debe descargar facturas digitales.



# **10. Estadísticas y Reportes**

## RF57 – Estadísticas de consumo
Debe generar gráficos.

## RF58 – Reportes financieros
Debe generar reportes de recaudo.

## RF59 – Métricas de uso
Debe mostrar uso de la plataforma.

## RF60 – Uso de app móvil
Debe mostrar métricas de la app.

## RF61 – Comparación de periodos
Debe comparar datos históricos.

## RF62 – Exportación de reportes
Debe exportar en PDF o Excel.



# **11. Monitoreo del Tanque**

## RF63 – Medición de presión
Debe registrar presión.

## RF64 – Medición de nivel
Debe registrar nivel de agua.

## RF65 – Visualización en tiempo real
Debe mostrar datos en tiempo real.

## RF66 – Alertas del sistema hídrico
Debe alertar valores anormales.



# **12. Aplicación Móvil (Funcionario)**

## RF67 – Inicio de sesión móvil
La app debe permitir login del funcionario.

## RF68 – Lista de usuarios
Debe mostrar usuarios registrados.

## RF69 – Búsqueda de usuarios
Debe permitir búsqueda.

## RF70 – Escaneo QR en app
Debe escanear QR del medidor.

## RF71 – Visualización de usuario
Debe mostrar datos del usuario.

## RF72 – Registro de medición
Debe registrar lecturas.

## RF73 – Generación de factura en campo
Debe generar factura inmediata.

## RF74 – Impresión desde app
Debe imprimir por Bluetooth.

## RF75 – IA en app
Debe generar observaciones.

## RF76 – Historial diario
Debe mostrar mediciones del día.

## RF77 – Historial por usuario
Debe mostrar historial por usuario.

## RF78 – Registro de actividad
Debe registrar acciones del funcionario.



# **13. Almacenamiento en la Nube**

## RF79 – Almacenamiento en la nube
Debe almacenar datos en la nube.

## RF80 – Copias de seguridad
Debe realizar backups automáticos.

## RF81 – Integridad de datos
Debe garantizar disponibilidad e integridad.