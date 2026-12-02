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

TCP frente a UDP: TCP es mas confiable, mas lento y con encabezado de 20 bytes como minimo. UDP es sin conexion, sin garantia de entrega, mas rapido y con encabezado de 8 bytes.

Con mis palabras cual es la diferencia:
TCP: Seria mas confiable, lento y se usa en la web,
UDP: No tiene conexión, no se confía su entrega, pero es mas rapido.

Las capas superiores del modelo OSI: Ya vimos las capas 3 (redes) y 4 (transporte); faltan las tres mas cercanas al usuario: sesión (5), presentación (6) y aplicación (7), que trabajan con datos, no con paquetes ni rutas.
