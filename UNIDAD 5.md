### Modelo OSI
¿Qué es?
Capa 1: Es la física, la que se que se pasa de forma física.
Capa 2: Es la de los datos, se pasa de manera digital.
Capa 3: Es la de la red, se pasa mediante la red.
Capa 4: Es la del transporte, es el que pasa las aplicaciones.

¿Para que sirve?
Capa 1: Hace la capa física en electricidad y de radio.
Capa 2: Es para diferentes cosas en una misma y checar errores. 
Capa 3: Checa otras redes y lleva cosas a un lugar.
Capa 4: Los pone de manera correcta y sin problemas.

Proceso de transporte: Lleva los datos entre las aplicaciones de los equipos finales: segmenta la informacion en el origen y la reenambla en el destino.

Funciones del transporte: Multiplexa: Las conversaciones usando puertos, de modo que varias aplicaiones comprten la misma conexion de red.

Puertos: de 26 bits (0-65535)

TCP: Esta orientado a conexion y es confiable: usa configuraciones, retransmite lo perdido, ordena los segmentos y controla el flujo; se usa en web, correo y transferencia de archivos.

Conexion TCP: Antes de enviar datos se establece la conexion en tres pasos, SYN, SYN-ACK y ACK, conocidos como acuerdo de tres vias. 

UDP: es sin conexion, y no confirma la entrega, pero su encabezado de 8 bytes lo hace rapido, se usa en DNS, VoLP, video en vivo y DHCP.

TCP frente a UDP: TCP es mas confiable, mas lento y con encabezado de 20 bytes como mínimo. UDP es sin conexión, sin garantía de entrega, mas rápido y con encabezado de 8 bytes.

Con mis palabras cual es la diferencia:
TCP: Seria mas confiable, lento y se usa en la web,
UDP: No tiene conexión, no se confía su entrega, pero es mas rápido.

Las capas superiores del modelo OSI: Ya vimos las capas 3 (redes) y 4 (transporte); faltan las tres mas cercanas al usuario: sesión (5), presentación (6) y aplicación (7), que trabajan con datos, no con paquetes ni rutas.

Capa 5: Sesión: Abre, mantiene y cierra el dialogo entre dos aplicados. Una sesión es una conversación que dura entre servidor y cliente.

Funciones de la capa de sesión: Controla el dialogo, inserta puntos de control para reanudar sin empezar de cero si falla la conexión, y hace el cierre ordenado sin perder datos. La autentificación la suele hacer la aplicación.


DNS
Definición: Sistema de nombres de dominio que traduce nombres legibles por humanos como ejemplo.com en direcciones IP numéricas como 192.0.2.1 para ubicar servidores en la red.

Ventajas: Evita recordar direcciones IP numéricas y permite cambiar la IP de un servidor sin que los usuarios cambien el dominio. Distribuye consultas mediante caché y servidores jerárquicos, reduciendo tiempos de respuesta y carga directa.

Desventajas: La propagación de cambios en registros DNS puede tardar y las entradas en caché pueden quedar desactualizadas temporalmente. Si un servidor DNS falla o sufre ataques, puede dificultar el acceso a los sitios.


HTTP vs HTTPS
Definición: 
HTTP es el protocolo base para transmitir páginas web y datos entre navegador y servidor sin cifrado. 
HTTPS es HTTP sobre una capa de cifrado TLS o SSL para proteger la comunicación.

Ventajas: 
HTTP: Simplicidad y menor sobrecarga inicial en conexiones locales o de prueba sin requisitos de certificado. 
HTTPS: Cifra los datos en tránsito, verifica la identidad del servidor mediante certificados e impide alteraciones intermedias.

Desventajas: 
HTTP: Los datos viajan en texto plano, expuestos a lectura o modificación en redes intermedias. 
HTTPS: Requiere configurar y renovar certificados TLS o SSL y añade un paso extra de negociación criptográfica al iniciar la conexión.

Diferencias: 
Seguridad: HTTP no cifra el contenido, HTTPS cifra la comunicación con TLS o SSL. 
Puerto estándar: HTTP suele usar el puerto 80, HTTPS suele usar el puerto 443. 
Autenticación e integridad: HTTPS valida el certificado del sitio y ayuda a garantizar que los datos no se alteren en el trayecto, HTTP no ofrece esa garantía por sí mismo.