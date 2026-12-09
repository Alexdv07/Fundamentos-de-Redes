### CAPA DE RED Y DE TRANSPORTE==


### IPv4
IPv4 es el protocolo de la capa de red que direcciona y enruta los paquetes entre redes, usando direcciones de 32 bits (unos 4,300 millones en total).

HISTORIA DE IPv4
IPv4 se definio en 1981 (RFC 791) dentro de la familia TCP/IP, diseñada por Vint Cerf y Bob Kahn

EN 1983 ARPANET adopto TCP/IP, el origen de lo que hoy es internet

Cómo se agotaron las direcciones 
Las 4,300 millones de direcciones parecían suficientes, pero se repartieron en bloques por clases: una Clase A daba más de 16 millones a una sola organización. Además, los dispositivos conectados crecieron sin parar.

En 2011 la IANA entregó sus últimos bloques a los registros regionales. Se alargó la vida de IPv4 con CIDR, las direcciones privadas y NAT; la solución definitiva es IPv6.

### IP publica
207.249.139.85
 
 **IP pública:** Es la dirección que identifica a tu red (a través de tu router) en todo **Internet**. Es única a nivel global, la asigna tu proveedor de servicios de internet (ISP) y es visible para las páginas o servicios externos a los que te conectas.
### IP privada 
172.26.35.100
 
 **IP privada:** Es la dirección que tu router le asigna a cada **dispositivo** (computadora, teléfono, televisión inteligente, impresora) dentro de tu red local o **LAN**. No es visible en Internet y los mismos números se pueden repetir en millones de hogares u oficinas diferentes.
### Características de IPv4
Es sin conexión(cada paquete viaja por separado), de mejor esfuerzo(no garantiza la entrega) e independientemente del medio (funciona sobre cobre; fibra o WI-fi)

### Encabezado IPv4
El encabezado mide 20 bytes como minimo y lleva la IP de origen, la IP de destino, el TTL (limite de saltos) y el campo protocolo (TCP)

### IPv6
Ipv6 usa direcciones de 128 bits y se creo pq las direcciones IPv4 se agotaron; permite un número práctimente ilimitado de dispositivos

### Historia IPv6
A inicios de los años 90 el IETF empezó a diseñar el reemplazo de IPv4 al prever que sus direcciones se agotarian.

Su especificación se publicó en 1995, se actualizó en 1998 (RFC 2460) y hoy está vigente en el RFC 8200 (2017).

La Evolución de las Direcciones IP:

### Cuantas direcciones tiene IPv6
Con 128 bits hay 2^128 direcciones: unos 340 sextillones (3.4 × 10^38), es decir, 2^96 veces más que IPv4.

### Ventajas de IPv6
Ventajas de IPv6

Ofrece un espacio de direcciones enorme, un encabezado simplificado de 40 bytes, autoconfiguración de direcciones y no usa broadcast: lo reemplaza el multicast.

### División de la red en grupos
Una red grande se divide en subredes: grupos de dispositivos organizados por ubicación, función o departamento, cada uno con su propio rango de direcciones.

### Por que dividir una red
Al dividir se reduce el tráfico de broadcast, mejora el rendimiento, se aplican políticas de seguridad por grupo y se facilita la administración.

### Actividad 3.4 
## DNS 

**Definición:** Es el "directorio telefónico" de internet. Traduce nombres de dominio legibles a direcciones IP numéricas para que los dispositivos encuentren los servidores web.

- **Ventajas:**
    
    - Evita recordar direcciones IP numéricas difíciles.
        
    - Acelera la navegación mediante **caché** (guarda consultas recientes).
        
    - Facilita cambios de servidor o balanceo de carga sin cambiar el nombre del sitio.
        
- **Desventajas:**
    
    - El DNS tradicional (sin cifrado) permite que terceros observen qué sitios consultas.
        
    - Es vulnerable a ataques como DNS spoofing o cache poisoning si no se protege (por ejemplo, con DNSSEC o DNS cifrado).
        
    - La propagación tras cambiar registros DNS puede tardar desde minutos hasta horas.
    

## HTTP vs. HTTPS

**Definición:**

- **HTTP:** Protocolo que define cómo viajan las solicitudes y respuestas web (texto, imágenes, datos) entre el navegador y el servidor en texto plano.

- **HTTPS :** Es HTTP sobre una capa de cifrado (**TLS**, sucesor de SSL) que protege la confidencialidad e integridad de los datos transmitidos y autentica la identidad del servidor.

### Diferencia clave

La diferencia central es la seguridad y el cifrado.  El HTTP envía los datos sin cifrar (legibles si son interceptados), mientras que HTTPS cifra la conexión mediante certificados digitales para evitar espionaje y alteración de datos en tránsito.

| **Aspecto**                 | **HTTP**                                   | **HTTPS**                      |
| --------------------------- | ------------------------------------------ | ------------------------------ |
| **Cifrado**                 | No                                         | Sí                             |
| **Puerto por defecto**      | 80                                         | 443                            |
| **Autenticación del sitio** | No                                         | Sí                             |
| **Uso actual**              | Solo pruebas locales o redirección a HTTPS | Estándar obligatorio en la web |

### Ventajas y desventas

- **HTTP — Ventajas:**
    
    - Menor sobrecarga inicial de conexión
    
    - Configuración simple en entornos locales o de pruebas.
    
- **HTTP — Desventajas:**
    
    - Datos expuestos en redes públicas o comprometidas (contraseñas, formularios, sesiones).
    
    - Los navegadores modernos lo marcan como "No seguro" y limita funciones web avanzadas.

- **HTTPS — Ventajas:**
    
    - Protege datos sensibles contra interceptación (_man-in-the-middle_) y modificaciones.
    
    - Verifica que te conectas al servidor legítimo y mejora la confianza y el posicionamiento SEO.

- **HTTPS — Desventajas:**
    
    - Requiere obtener, instalar y renovar un certificado TLS/SSL.
    
    - Añade una ligera latencia inicial al establecer la conexión cifrada.

### Funciones de la capa sesión 
Controla el diálogo (quién habla y cuándo, en half duplex o full duplex), inserta puntos de control para reanudar sin empezar de cero si falla la conexión, y hace el cierre ordenado sin perder datos. La autenticación la suele hacer la aplicación

## Capa 6

La capa de presentación prepara los datos para que el otro extremo los entienda. Sus tres tareas principales son traducir formatos, comprimir y cifrar.

### Traducción, compresión y cifrado

***Traducir*** convertir a un formato común (ASCII, Unicode, JPEG, PNG, MP4, JSON, XML).

***Comprimir:*** enviar menos bits. Cifrar: proteger el contenido; hoy lo hace TLS, el candado de HTTPS

### Capa 7: Aplicación

Es la capa con la que interactúa el usuario, pero no es el programa: es el protocolo que el programa usa en la red. El navegador es el programa; HTTP es el protocolo de capa 7.

### Cliente-servidor y punto a punto
En el modelo cliente-servidor el cliente pide y el servidor responde (web, correo, DNS). En el modelo punto a punto (P2P) cada equipo puede ser cliente y servidor a la vez. Cada servicio escucha en un puerto.

## HTTP y HTTPS

Son los protocolos de la web: el cliente envía una solicitud (GET pide un recurso, POST envia datos) y el servidor devuelve una respuesta con un código: 200 correcto, 404 no encontrado, 500 error del servidor. Usan TCP, puerto 80 (HTTP) y 443 (HTTPS)

### DNS 
El DNS traduce nombres de dominio a direcciones IP, para no tener que memorizarlas. El equipo pregunta al servidor DNS, este devuelve la IP y el navegador se conecta a ella. Usa el puerto 53, normalmente con UDP

Protocolo || Para q sirve