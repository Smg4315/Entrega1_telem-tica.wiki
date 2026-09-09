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


## <a id="mens"> 4.1. Tipos de mensajes </a>


## <a id="sintaxis"> 4.2. Sintaxis preliminar </a>


# <a id="rules"> 5. Reglas básicas de comunicación </a>


# <a id="ME"> 6. Máquinas de estados </a>


# <a id="UDP"> 7. Análisis preliminar sobre el uso de TCP y UDP </a>




