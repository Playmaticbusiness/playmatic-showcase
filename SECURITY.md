# Seguridad

## Reportar una vulnerabilidad

Si encuentras un problema de seguridad en Playmatic, escríbenos a
[eblanco@playmatic.es](mailto:eblanco@playmatic.es) con los detalles y los
pasos para reproducirlo. Por favor, no lo publiques antes de que podamos
corregirlo.

## Prácticas del proyecto

- Los secretos (claves de API, tokens de Meta, contraseñas de base de datos)
  viven solo en variables de entorno; nunca en el código ni en el historial
  del repositorio. Los ficheros `.env.example` contienen únicamente
  placeholders.
- Las credenciales de cada restaurante se guardan cifradas en reposo.
- El webhook de Meta verifica la firma de cada evento y rechaza los que no
  la superan.
- La sesión del panel usa cookies `httpOnly`; no hay tokens accesibles desde
  JavaScript.
