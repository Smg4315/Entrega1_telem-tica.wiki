# Propuesta inicial - NetMonitor

# Tabla de Contenidos
* [1. Descripción general del problema](#Intro)
* [2. Arquitectura propuesta](#Ref)
* [3. Entidades participantes](#SR)
* [4. Protocolo de aplicación - NetMonitor Protocol](#Protocolo)
     * [4.1. Tipos de mensajes](#mens)
     * [4.2. Sintaxis preliminar](#sintaxis)
* [5. Reglas básicas de comunicación](#rules)
* [6. Máquinas de estados](#ME)
* [7. Análisis preliminar sobre el uso de TCP y UDP](#UDP)


# <a id="Intro"> 1. Descripción general del problema </a>

En una infraestructura tecnológica pueden existir diferentes dispositivos (nodos) que necesitan ser monitoreados constantemente. Estos pueden generar métricas como uso de CPU, memoria, temperatura, batería, disponibilidad o estado operativo.

El problema surge cuando esta información está distribuida entre distintos nodos y no existe un mecanismo centralizado para recibirla, almacenarla y consultarla. Además, algunos cambios en el estado de los nodos pueden representar eventos importantes, como temperaturas elevadas, batería baja, fallas o pérdida de conectividad.

Por esto, se propone **NetMonitor**, un sistema distribuido que permita que diferentes nodos envíen periódicamente información de monitoreo a un servidor central. El servidor será responsable de mantener el estado de los nodos y atender las consultas realizadas por clientes administrativos mediante un **protocolo propio de capa de aplicación**.

# <a id="Ref"> 2. Arquitectura propuesta </a>

La arquitectura seguirá un **modelo cliente-servidor**. Se contarán con al menos dos nodos de monitoreo, un servidor central y uno o varios clientes administrativos. Los nodos se comunicarán directamente con el servidor y los clientes obtendrán la información desde este, sin comunicación directa nodo-cliente.

<img width="415" height="331" alt="Screenshot 2026-09-09 at 9 29 16 AM" src="https://github.com/user-attachments/assets/10ee63aa-215d-412f-a879-a9742bbd3cb5" />

**El servidor será el componente central** y tendrá las siguientes responsabilidades:

-	Registrar los nodos.
-	Recibir información periódica de estado.
-	Recibir eventos.
-	Mantener el estado actual de cada nodo.
-	Mantener datos históricos para las consultas.
-	Atender múltiples clientes simultáneamente.
-	Responder las consultas de los clientes.
-	Registrar las comunicaciones en archivos de log.

El cliente tendrá una interfaz sencilla para visualizar el estado actual y consultar al menos cinco datos históricos por nodo.

Para el desarrollo de este protocolo de aplicación, los siguientes **protocolos son requeridos**:

**DNS:** El cliente y los nodos utilizarán el nombre del servidor para establecer la comunicación, evitando direcciones IP codificadas en el código. 
 
**LDAP:** Se utilizará un servicio LDAP para la autenticación y gestión de perfiles de los usuarios administrativos. De esta forma, el acceso a las funciones del cliente estará controlado mediante credenciales y perfiles.

# <a id="SR"> 3. Entidades participantes </a>

| **Entidad** | **Función** |
|--------------|----------------|
| **Nodo** | Dispositivo monitoreado. Envía información de estado y eventos al servidor. |
| **Servidor central** | Recibe, valida y mantiene la información de los nodos; atiende consultas de los clientes. |
| **Cliente administrativo** | Permite a usuarios autenticados consultar y visualizar la información. |

Adicionalmente, se deben implementar protocolos "terceros" para implementación de funcionalidades como: solución de nombres evitando direcciones IP quemadas (DNS), sistema de autenticación de usuarios (LDAP)

# <a id="Protocolo"> 4. Protocolo de aplicación - NetMonitor Protocol </a>

Se propone diseñar **NetMonitor Protocol**, un protocolo de capa de aplicación encargado de definir los mensajes y reglas para la comunicación entre nodos, servidor y clientes. El objetivo es utilizar la **API de Sockets Berkeley** con la debida correspondencia al    
uso de protocolos UDP y TCP (especificado posteriormente).

## <a id="mens"> 4.1. Tipos de mensajes </a>

| **Mensaje** | **Emisor → Receptor** | **Propósito**
|--------------|----------------|----------------|
| **REGISTER** | Nodo → Servidor | Registrar un nodo. |
| **STATUS** | Nodo → Servidor | Enviar información periódica de estado. |
| **EVENT** | Nodo → Servidor | Reportar un evento importante. |
| **ACK** | Servidor → Nodo | Confirmar la recepción de un mensaje cuando corresponda. |
| **QUERY** | Cliente → Servidor | Solicitar información actual o histórica. |
| **RESPONSE** | Servidor → Cliente | Responder una consulta. |
| **ERROR** | Servidor → Cliente/Nodo | Informar que una solicitud no pudo procesarse. |

**Especificación del servicio**
Estas son las operaciones que ofrece **NetMonitor Protocol**:

-	**Registro:** El nodo solicita incorporarse al sistema mediante REGISTER y espera confirmación ACK. El servidor guarda su identificador y estado inicial.
-	**Monitoreo:** El nodo envía STATUS periódicamente; el servidor actualiza su estado y conserva los datos necesarios para el historial.
-	**Eventos:** El nodo utiliza EVENT para situaciones relevantes, como alta temperatura, batería baja o fallas.
-	**Consulta:** El cliente utiliza QUERY para solicitar el estado actual o historial al servidor y recibe RESPONSE.
-	**Errores:** El servidor utiliza ERROR cuando detecta mensajes o parámetros que no puede procesar.

## <a id="sintaxis"> 4.2. Sintaxis preliminar propuesta </a>

Inicialmente se propone utilizar mensajes de texto con campos separados por el carácter **|**. La estructura general será:

$$
TIPO | ID | NODE ID | DATOS
$$

Donde:

-	**TIPO:** Identifica la operación: REGISTER, STATUS, EVENT, ACK, QUERY, RESPONSE o ERROR.
-	**ID:** Identificador único del mensaje.
-	**NODE_ID:** Identificador del nodo involucrado.
-	**DATOS:** Información específica de la operación.

**Ejemplos de sintaxis**

**Operación de registro:** REGISTER|001|NODE01
**Respuesta:** ACK|001|REGISTER|NODE01

**Operación de estado:** STATUS|002|NODE01|CPU=45|MEM=62|TEMP=38|BAT=87 
**Respuesta:** ACK|002|STATUS|NODE01

# <a id="rules"> 5. Reglas básicas de comunicación </a>

-	Un nodo debe registrarse antes de enviar información de estado o eventos.
-	Cada nodo tendrá un identificador único.
-	Cada mensaje tendrá un identificador para relacionar solicitudes y respuestas.
-	El servidor validará el tipo, estructura y parámetros de los mensajes recibidos.
-	Un nodo desconocido no podrá enviar información al sistema.
-	Los clientes deberán autenticarse antes de realizar consultas.
-	Los clientes no se comunicarán directamente con los nodos.
-	El servidor mantendrá el estado actual y los datos históricos necesarios para las consultas.
-	Las peticiones y respuestas relevantes serán registradas en el sistema de logs.
-	Ante una desconexión o error de comunicación, la aplicación realizará un manejo controlado sin terminar todo el servicio.

# <a id="ME"> 6. Máquinas de estados </a>

**Para los nodos en general:**

<img width="426" height="364" alt="Screenshot 2026-09-09 at 10 38 44 AM" src="https://github.com/user-attachments/assets/0a2894ab-34b9-463e-bf8b-5a1a00ae74d9" />

**Estados en esta maquina de estados: **

-	**Inicial:** El nodo aún no está registrado.
-	**Registrando:** Se envió la solicitud de registro y se espera respuesta.
-	**Activo:** El nodo está registrado y puede enviar información.
-	**Enviando:** Transmite métricas o eventos.
-	**Desconectado:** Se detectó una pérdida de comunicación y se intentará recuperar la conexión.

**Para los clientes administrativos:**

<img width="165" height="421" alt="Screenshot 2026-09-09 at 10 41 05 AM" src="https://github.com/user-attachments/assets/94ed9bec-280c-461e-9aa1-b7b5a28c0bf0" />

**Nota:** Si las credenciales son incorrectas, el cliente no tendrá acceso a las funciones de consulta.

# <a id="UDP"> 7. Análisis preliminar sobre el uso de TCP y UDP </a>

Proponemos utilizar ambos protocolos de transporte según el tipo de información que se este transportando:

| **Mensaje** | **Transporte** | **Justificación preliminar**
|--------------|----------------|----------------|
| **REGISTER** | TCP | El registro debe llegar correctamente y en orden. |
| **STATUS** | UDP | Es periódico; una pérdida ocasional puede tolerarse porque llegará una nueva actualización. |
| **EVENT** | TCP | Representa información importante que no se debería perder. |
| **QUERY** | TCP | El cliente necesita recibir una respuesta confiable. |
| **RESPONSE** | TCP | La respuesta debe recibirse completa y correctamente. |
| **ACK** | Según el transporte | Confirma mensajes cuando sea necesario. |
| **ERROR** | TCP | Se requiere entregar correctamente la información del error. |


