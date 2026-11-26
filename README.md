# Informe de Auditoría de Red Wi-Fi Insegura

## Introducción
HTTP envía los datos en texto plano sin cifrar, por lo que terceros en la misma red pueden leerlos o modificarlos. HTTPS cifra la comunicación y protege los datos en tránsito.

## Sitio analizado
Se ingresó a http://neverssl.com (redirigido a http://clearshinyysoothingsunrise.neverssl.com/online/), se abrió la pestaña Network en las herramientas de desarrollador (F12), se recargó la página y se revisó la primera solicitud (online/).

## Evidencia observada
En Network > Headers se comprobó que la conexión usa HTTP sin cifrar (puerto 80) con respuesta 200 OK y los siguientes datos visibles:
- URL solicitada: http://clearshinyysoothingsunrise.neverssl.com/online/
- Método HTTP: GET
- Host: clearshinyysoothingsunrise.neverssl.com (con Referer en http://neverssl.com/)
- User-Agent: identifica el navegador y sistema del equipo

![Vista general de la solicitud HTTP en Network](evidencia-general.JPG)

Muestra la solicitud online/, el método GET, el estado 200 OK, el puerto 80 y el tipo de contenido.

![Encabezados de la solicitud HTTP en Network](evidencia-headers.JPG)

Muestra los encabezados enviados, incluyendo Host, Referer y User-Agent.

## Riesgos encontrados
En una red Wi-Fi pública, navegar por HTTP permite que alguien en la misma red intercepte el tráfico. Aunque no se descarguen archivos ni haya contraseñas ingresadas, puede quedar expuesta la navegación, URLs, encabezados, sesiones o identidad, incluso si la red tiene contraseña compartida.

## Cómo ayuda una VPN
Una VPN crea un túnel mediante encapsulamiento y cifrado del tráfico entre el dispositivo y el servidor VPN. Ese cifrado y protección del tráfico resguardan los datos frente a terceros en la red pública y mejoran la privacidad (complementando el uso de HTTPS).

## 3 Reglas de Oro
1. No enviar datos sensibles ni iniciar sesión en sitios HTTP en redes Wi-Fi públicas.
2. Usar una VPN confiable en redes públicas para proteger el tráfico en un túnel cifrado.
3. Verificar HTTPS, cerrar sesiones al terminar y evitar conexiones automáticas a redes desconocidas.
