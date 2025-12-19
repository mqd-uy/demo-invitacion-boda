# Invitación de boda (versión anonimizada)

Esta es una versión anonimizada de una página web de invitación de boda. Presenta la información básica del evento sin publicar nombres reales, ubicaciones exactas ni teléfonos reales.

## Qué ofrece la página
- Portada con imagen principal y música opcional.
- Cuenta regresiva configurable para la fecha del evento.
- Secciones de ceremonia y recepción con textos placeholder y enlaces de mapa anonimizados.
- Botón de RSVP vía WhatsApp usando un número dummy.
- Accesos rápidos para agregar el evento a calendarios populares (Google, Outlook, Microsoft 365, Apple, Yahoo) usando fechas de ejemplo.
- Galería de imágenes y secciones informativas (dress code, actividades, alojamientos) con datos genéricos.
- Animaciones y efectos visuales basados en jQuery, Bootstrap y ClassyCountdown.

## Enfoque de privacidad
- Nombres reemplazados por placeholders.
- Ubicaciones y enlaces de mapa anonimizados (URLs de ejemplo sin coordenadas reales).
- Número de WhatsApp de prueba; debe sustituirse por uno real solo al compartir con invitados.
- Recursos multimedia (fotos, audios) deben revisarse antes de publicarlos para evitar información sensible.

## Cómo adaptarla
1. Actualiza fecha y horarios en `index.html` para la cuenta regresiva y los links de calendario.
2. Reemplaza placeholders por nombres reales si corresponde y solo en el entorno privado de los invitados.
3. Sustituye los enlaces de mapa por direcciones reales cuando sea seguro hacerlo.
4. Cambia el número de WhatsApp por el contacto oficial para confirmaciones.
5. Revisa las imágenes de `assets/img/`.

## Tecnologías usadas
- HTML, CSS y JavaScript estático.
- Bootstrap, jQuery, ClassyCountdown, Fancybox y Parallax para estilos y efectos.

## Aviso
No se incluyen secretos ni tokens en el código. Cualquier despliegue debe gestionar credenciales y datos sensibles mediante variables de entorno o servicios de secretos.
