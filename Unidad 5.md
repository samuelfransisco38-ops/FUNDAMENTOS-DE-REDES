
### ### DHCP
El cliente obtiene su configuración en cuatro pasos, DORA: Discover, Offer, Request y
Acknowledge. El primer mensaje es un broadcast.
El servidor entrega I, mascara, puerta de enlace y DNS.

Para que sirve DHCP 
DHCP (protocolo de config dinamica de host )
es un servicio que asigna dirreccciones IP automaticamente a los equipos de la red
Evita configurar cada equipo a mano y los confligtos por direcciones duplicadas }
## Proceso DHCP (DORA)

| Mensaje | Acrónimo | Flujo | Destino (L3 / L2) | Función principal |
| :--- | :---: | :--- | :--- | :--- |
| **1. DHCP Discover** | **D** | Cliente $\rightarrow$ Servidor(es) | Broadcast (`255.255.255.255` / `FF:FF:FF:FF:FF:FF`) | El cliente busca servidores DHCP disponibles en la subred al no tener IP configurada (usa origen `0.0.0.0`). |
| **2. DHCP Offer** | **O** | Servidor $\rightarrow$ Cliente | Unicast o Broadcast | El servidor ofrece una configuración de red (IP disponible, máscara, *gateway*, DNS y tiempo de *lease*). |
| **3. DHCP Request** | **R** | Cliente $\rightarrow$ Servidor(es) | Broadcast (`255.255.255.255` / `FF:FF:FF:FF:FF:FF`) | El cliente acepta formalmente una oferta (indicando el servidor elegido con la opción 54) y descarta el resto. |
| **4. DHCP Ack** | **A** | Servidor $\rightarrow$ Cliente | Unicast o Broadcast | El servidor confirma la asignación, registra el *lease* y autoriza al cliente a usar la dirección IP. |

> [!note] Unicast vs. Broadcast en Offer y Ack
> Aunque el cliente aún no tiene la IP asignada durante el **Offer** y el **Ack**, el servidor suele enviarlos por **Unicast** apuntando a la MAC del cliente y a la IP ofrecida. Si el cliente activa el *Broadcast Flag* (porque su pila TCP/IP no acepta unicast sin interfaz configurada), el servidor responde por **Broadcast**.

### Mensajes adicionales del ciclo de vida
- **DHCP NAK:** El servidor rechaza la solicitud (ej. renovación de una IP que ya no corresponde a la subred).
- **DHCP Release:** El cliente libera voluntariamente su IP antes de que expire el *lease*.
- **DHCP Decline:** El cliente avisa al servidor que la IP ofrecida ya está en uso en la red (detectado vía *Gratuitous ARP*).



Tiempo de concesión 

La dirrección  se entrega en préstamo por un tiémpo de concesión (laase), no de forma permanente .

El cliente renueva a la mitad del tiempo; en Windows,ipconfig/release libera la dirección e ipconfig/renew pide otra 



### Actividad 5.1
| Capa       | ¿Qué es?                                                                                                                                           | ¿Para qué sirve?                                                                                                                                        |
| :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Capa 2** | Es donde los dispositivos se hablan por su dirección física (la MAC) dentro de la misma red local. Aquí entran los switches y las tramas (frames). | Para mover datos de un dispositivo a otro dentro de la misma red (como en tu casa u oficina) sin hacerse bolas y detectando si algún dato llegó dañado. |
| **Capa 3** | Es la capa de las direcciones IP y los routers. Aquí los datos ya se llaman paquetes y dejan de estar encerrados en la red local.                  | Para encontrar el mejor camino y mandar los datos de una red a otra hasta que lleguen a su destino final (básicamente, hace que funcione el internet).  |
| **Capa 4** | Es la capa que controla la entrega de los datos de aplicación a aplicación usando puertos (como TCP y UDP).                                        | Para asegurar que los datos lleguen completos y en orden (si usas TCP) o mandarlos rápido sin importar si se pierde algo en el camino (si usas UDP).    |

### Actividad 5.2:

**UDP:**
El UDP son transferencias de datos no garantizados con encabezados de 8 bits, basicamente son videos en vivo, juegos en linea, o cualquier otro servicio que dependa de otro en tiempo real

**TCP:**
El TCP son trasnmisiones de datos mas lentos pero garantizados, datos estaticos como lo es google, o servicios que ya estan predefinidos anteriormente.

### Actividad 5.3 
**DNS**

* **Definición:** Es como la agenda telefónica de internet. En lugar de que tengas que aprenderte números largos y difíciles (direcciones IP) para entrar a una página, el DNS traduce el nombre fácil que escribes (como `google.com`) al número exacto que entiende tu computadora para conectarse.
* **Ventajas:**
* No tienes que memorizar números complicados para navegar.
* Si una página web cambia de computadora o de servidor por detrás, tú sigues entrando con el mismo nombre de siempre sin notar el cambio.
* Ayuda a repartir a los visitantes entre varios servidores para que una página muy visitada no se sature ni se caiga.
* Guarda recuerdos temporales (caché) de las páginas que ya visitaste para que la próxima vez carguen más rápido.


* **Desventajas:**
* La primera vez que entras a un sitio nuevo tarda una fracción de segundo extra en buscar su dirección.
* En su versión básica, esa búsqueda viaja sin protección, por lo que un atacante podría engañar al sistema para mandarte a una página falsa.
* Cuando el dueño de una página hace un cambio técnico en su dominio, puede tardar varias horas en actualizarse para todo el mundo.



---

**HTTP vs HTTPS**

* **Definición:**
* **HTTP:** Es el lenguaje básico que usan tu navegador y una página web para enviarse textos, fotos y videos. El problema es que toda la información viaja "al descubierto", como si mandaras una postal que cualquiera en el camino puede leer.
* **HTTPS:** Es exactamente lo mismo, pero con un candado de seguridad. Toda la información viaja cifrada (revuelta con un código secreto) para que nadie más pueda leerla ni modificarla en el trayecto.


* **Ventajas (de usar HTTPS en lugar de HTTP):**
* **Privacidad:** Protege tus contraseñas, tarjetas y datos personales para que nadie en la misma red Wi-Fi (como en una cafetería o aeropuerto) pueda espiar lo que haces.
* **Seguridad contra cambios:** Asegura que la página que ves es la original y que nadie le metió virus o anuncios falsos en el camino.
* **Confianza:** Verifica mediante un certificado digital que realmente estás en la página oficial (por ejemplo, la de tu banco) y no en una copia falsa.
* **Buen funcionamiento:** Hoy en día, navegadores como Chrome te advierten con un mensaje de "No es seguro" si entras a un sitio HTTP y bloquean varias funciones modernas de la página.


* **Desventajas (de usar HTTPS en lugar de HTTP):**
* **Un poco más de trabajo para los servidores:** Cifrar y descifrar los datos requiere un esfuerzo extra de procesamiento, aunque en dispositivos actuales es casi imperceptible.
* **Mantenimiento obligatorio:** El dueño de la página tiene que tramitar y renovar un certificado de seguridad cada cierto tiempo; si se le olvida y caduca, los usuarios verán una pantalla de error y no podrán entrar.
* **Más difícil de revisar en empresas:** En oficinas o escuelas donde filtran el internet para evitar distracciones o virus, es más complicado revisar qué tráfico pasa porque todo va cifrado.

Funciones de la capa de sesión
controla el diálogo (quién habla y cuándo , en half duplex o full duplex), inserta puntos de control para reanudar sin empezar de cero si falla la conexión , y hace el cierre ordenado sin perder datos. La autenticación la suele 

### Capa 6: presentación 
La capa de presentación prepara los datos para que el otro extremo  los entienda. Sus tres tareas principales son traducir formatos,comprimir y cifrar.

Traducción , comprensión y cifrado 

Traducir: convertir en un formato común (ASCII,Unicode,JPEG,PNG,MP4,JSON,XML)
Comprimir: enviar menos bits.Cifrar :proteger el contenido; hoy lo hace TLS , el candado de HTTPS.
### Capa 7 : aplicación 
Es la capa con la que  interactúa el usuario, pero no es el programa : es el protocolo que programa usa en la red . El navegador es el programa ; HTTP es el protocolo de capa 7

**DNS de Google**:
Las direcciones principales del servicio gratuito de resolución de nombres [Google Public DNS](https://developers.google.com/speed/public-dns?hl=es-419) son **8.8.8.8** y **8.8.4.4**.

Direcciones IP

- **IPv4 primario:** `8.8.8.8`

- **IPv4 secundario:** `8.8.4.4`

**DNS de CloudFare:**

Puedes configurar estas direcciones en tu dispositivo o router para navegar más rápido y con mayor privacidad: 

- **Estándar (sin filtros):**
    - IPv4 primario: `1.1.1.1`
    - IPv4 secundario: `1.0.0.1`