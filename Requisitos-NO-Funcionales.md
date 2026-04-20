# 1. Rendimiento

RNF01 – Tiempo de respuesta
El sistema debe responder a las solicitudes del usuario en un tiempo máximo de 3 segundos en condiciones normales de operación.

RNF02 – Generación de facturas
El sistema debe generar una factura en un tiempo máximo de 5 segundos después de registrar una medición.

RNF03 – Sincronización de datos
La aplicación móvil debe sincronizar los datos almacenados localmente en un tiempo máximo de 30 segundos después de recuperar conexión.



# 2. Disponibilidad

RNF04 – Disponibilidad del sistema
La plataforma web debe estar disponible al menos el 99 % del tiempo mensual.

RNF05 – Operación sin conexión
La aplicación móvil debe permitir registrar mediciones aun cuando no exista conexión a internet.

RNF06 – Recuperación ante fallos
El sistema debe restaurar su operación en un tiempo máximo de 15 minutos después de una falla crítica.



# 3. Seguridad

RNF07 – Cifrado de datos
El sistema debe cifrar la información sensible de usuarios y funcionarios durante almacenamiento y transmisión.

RNF08 – Control de acceso
El sistema debe restringir el acceso a funcionalidades según el rol del usuario.

RNF09 – Protección contra accesos no autorizados
El sistema debe bloquear el acceso después de 5 intentos fallidos consecutivos de inicio de sesión.

RNF10 – Respaldo de información
El sistema debe realizar copias de seguridad automáticas diariamente.



# 4. Usabilidad

RNF11 – Facilidad de uso
La interfaz debe ser intuitiva para que un funcionario pueda utilizarla con una capacitación menor a 10 minutos.

RNF12 – Diseño adaptable
La plataforma web debe adaptarse correctamente a computadoras, tablets y teléfonos móviles.

RNF13 – Claridad visual
El sistema debe presentar la información con un diseño claro y comprensible para usuarios con bajo nivel tecnológico.



# 5. Compatibilidad

RNF14 – Compatibilidad de navegadores
La plataforma web debe funcionar correctamente en:

Google Chrome
Mozilla Firefox
Microsoft Edge

RNF15 – Compatibilidad móvil
La aplicación móvil debe ser compatible con dispositivos Android versión 10 o superior.

RNF16 – Compatibilidad con impresora
La aplicación debe ser compatible con impresoras térmicas Bluetooth certificadas por el sistema.



# 6. Escalabilidad

RNF17 – Escalabilidad de usuarios
El sistema debe soportar al menos 5000 usuarios registrados sin pérdida significativa de rendimiento.

RNF18 – Escalabilidad modular
El sistema debe permitir agregar nuevos módulos sin afectar los existentes.



# 7. Mantenibilidad

RNF19 – Facilidad de mantenimiento
El sistema debe permitir realizar actualizaciones sin afectar la información almacenada.

RNF20 – Registro de errores
El sistema debe registrar automáticamente errores para facilitar mantenimiento técnico.



# 8. Integridad de datos

RNF21 – Integridad de información
El sistema debe garantizar que los datos no sean alterados sin autorización.

RNF22 – Consistencia de sincronización
La información registrada offline debe coincidir con la información almacenada en la nube tras sincronizarse.



# 9. Interoperabilidad

RNF23 – Integración con servicios externos
El sistema debe integrarse correctamente con:

WhatsApp
SMS
PSE
Sensores del tanque
RNF24 – Comunicación entre módulos

Los módulos web, móvil y chatbot deben compartir información en tiempo real.



# 10. Confiabilidad

RNF25 – Precisión en cálculos
El sistema debe calcular el consumo y facturación con una precisión del 100 % según la fórmula configurada.

RNF26 – Disponibilidad de historial
El sistema debe conservar el historial completo de usuarios durante al menos 5 años.