#### Actividad 5.1

Capa 2
¿Qué es?
Es la capa de Enlace de datos

¿Para que sirve?
Es en la que se mandan las tramas localmente atraves de direcciones MAC

Capa 3
¿Qué es?
Es la capa de Red

¿Para que Sirve?
Utiliza las IP para mandar paquetes atraves de distintas redes

Capa 4
¿Qué es?
Es la capa del Transporte

Para que sirve?
Envía Segmentos mediante el uso de Puertos y utiliza los TCP o UDP

#### Actividad 5.2

¿Qué es el UDP?
Es un protocolo de transporte que manda paquetes de datos de forma rapida y sin conexion, no importa si están en orden o llegan en orden

¿Qué es TCP?
Es el protocolo principal que garantiza que los datos lleguen completos, que no tengan errores y que estén en orden

#### Activdad 5.3

DNS

Definicion:
El DNS (Sistema de Nombres de Dominio) es como la agenda telefónica de internet: traduce nombres de dominio legibles en direcciones IP numéricas que los servidores usan para localizarse entre sí.

Ventajas:
Facilidad de uso: Permite recordar nombres en lugar de secuencias numéricas de IP.

Flexibilidad y escalabilidad: Permite cambiar la IP de un servidor sin que el usuario tenga que modificar cómo accede al sitio.

Rendimiento mediante caché: Los servidores DNS y navegadores almacenan respuestas temporales para acelerar futuras visitas.
   
Balanceo y redundancia: Facilita repartir tráfico entre varios servidores o redirigir a nodos cercanos.

Desventajas:
Riesgos de seguridad: El DNS tradicional sin cifrado es vulnerable a ataques como _DNS spoofing_ o _cache poisoning_ si no se usan medidas de protección.

Privacidad limitada sin cifrado: Las consultas DNS clásicas pueden ser observadas por intermediarios o proveedores de red.

Propagación lenta de cambios: Al actualizar registros DNS, los cambios pueden tardar en reflejarse globalmente debido a los tiempos de caché (_TTL_).

Punto crítico de disponibilidad: Si un servidor DNS falla o sufre un ataque, los dominios asociados pueden volverse inaccesibles.

HTTP VS HTTPS

Definicion:
HTTP (_HyperText Transfer Protocol_) es el protocolo estándar para transferir datos (páginas web, imágenes, APIs) entre un navegador o cliente y un servidor web. Envía la información en texto plano.

HTTPS (_HyperText Transfer Protocol Secure_) es **HTTP** sobre una conexión cifrada mediante **TLS** (sucesor de **SSL**). Protege la comunicación entre el cliente y el servidor.

Ventajas:

Ventajas de HTTP:

Menor sobrecarga inicial al no negociar cifrado TLS.
 
Configuración más sencilla en entornos locales o de prueba sin certificados.

Ventajas de HTTPS:

Cifrado: Impide que terceros lean el contenido transmitido.

Autenticación: Verifica la identidad del servidor mediante certificados digitales.

Integridad: Ayuda a detectar si los datos fueron modificados durante el envío.

Confianza y SEO: Los navegadores marcan los sitios HTTP como "No seguro" y los motores de búsqueda suelen priorizar HTTPS.

Desventajas:
Desventajas de HTTP:

 Sin cifrado: Cualquiera en la red intermedia puede leer datos como contraseñas o formularios.

Sin autenticación del servidor: No garantiza que el sitio sea quien dice ser.
   
Menor integridad: Los datos pueden alterarse en tránsito sin detección criptográfica.

**Desventajas de HTTPS:**

Requiere obtener, instalar y renovar certificados TLS/SSL.

Añade una ligera latencia inicial por el _handshake_ TLS (aunque muy reducida con redes y protocolos modernos).

Diferencias:

|**Característica**|**HTTP**|**HTTPS**|
|---|---|---|
|**Seguridad / Cifrado**|No cifrado (texto plano)|Cifrado con TLS/SSL|
|**Puerto por defecto**|`80`|`443`|
|**Certificado digital**|No requiere|Requiere certificado TLS/SSL|
|**Autenticación e integridad**|No garantizadas por el protocolo|Verificadas mediante certificados y firmas|
|**Uso recomendado**|Solo pruebas locales o redes aisladas|Prácticamente toda la web pública|



