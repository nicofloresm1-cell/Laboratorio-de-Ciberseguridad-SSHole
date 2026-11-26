# Laboratorio de Ciberseguridad: SSHole (CVE-2026-123158)

## 1. Introducción

En este laboratorio se estudió la vulnerabilidad **SSHole (CVE-2026-123158)**, un fallo crítico de autenticación presente en determinadas configuraciones de OpenSSH sobre sistemas Linux que utilizan `musl libc` sin módulos PAM.

La vulnerabilidad permite que un atacante obtenga acceso SSH sin conocer la contraseña legítima de una cuenta. El problema se produce por una colisión entre el valor de error devuelto por la función `crypt()` de musl y el valor utilizado para identificar cuentas sin contraseña válida.

El objetivo del laboratorio fue comprender el funcionamiento de esta vulnerabilidad y realizar un análisis forense de una máquina comprometida, identificando los rastros dejados por el atacante.

## 2. Objetivos

- Comprender el funcionamiento de la vulnerabilidad SSHole.
- Identificar los componentes del sistema que permiten su explotación.
- Analizar el mecanismo de bypass de autenticación.
- Examinar los registros y archivos del sistema comprometido.
- Reconstruir las acciones realizadas por el atacante.
- Identificar posibles mecanismos de movimiento lateral y exfiltración de información.
- Proponer medidas de mitigación y endurecimiento.

## 3. Desarrollo teórico

### 3.1. Arquitectura y dependencias

Para que un sistema sea vulnerable deben coincidir determinadas condiciones:

- Sistema Linux que utilice `musl libc`, como Alpine Linux.
- OpenSSH vulnerable, anterior a la versión corregida 10.6p2, o un paquete de distribución sin el parche correspondiente.
- Servicio SSH sin utilizar PAM para validar las contraseñas.
- Autenticación mediante contraseña habilitada.
- Existencia de una cuenta cuyo campo de contraseña en `/etc/shadow` contenga exactamente `*`.
- Existencia de otra cuenta con un hash SHA-256 o SHA-512 que permita obtener un salt criptográfico.

Los sistemas tradicionales basados en glibc no presentan este comportamiento de la misma manera. Además, cuando OpenSSH utiliza PAM para gestionar la autenticación, evita el recorrido vulnerable de validación directa mediante `crypt()`.

### 3.2. Mecánica de la colisión

El problema se origina por la interacción entre OpenSSH y la biblioteca musl.

Cuando un atacante proporciona una contraseña superior a 256 bytes, la función `crypt()` de musl rechaza la cadena y devuelve `*` como indicador de error.

Por otro lado, algunas cuentas del sistema utilizan también el valor `*` en `/etc/shadow` para indicar que no tienen una contraseña válida.

OpenSSH puede utilizar el salt de otra cuenta que tenga un hash SHA-256 o SHA-512 para realizar el cálculo de autenticación, incluso cuando la cuenta objetivo no dispone de un hash válido.

El resultado es una colisión:

- Valor devuelto por `crypt()`: `*`.
- Valor almacenado en `/etc/shadow`: `*`.
- Resultado de la comparación: coincidencia.

Debido a esta condición, el sistema puede interpretar incorrectamente el error criptográfico como una autenticación válida.

El fallo permite utilizar contraseñas de entre 257 y 1024 bytes bajo las condiciones específicas de explotación.

### 3.3. Mitigación y endurecimiento

Además de actualizar OpenSSH a una versión corregida, se pueden implementar las siguientes medidas:

**Medida 1: Deshabilitar la autenticación mediante contraseña**

Editar el archivo:

`/etc/ssh/sshd_config`

Establecer:

```bash
PasswordAuthentication no
```

De esta manera, las conexiones SSH deberán utilizar otro mecanismo de autenticación, preferentemente claves públicas.

Antes de aplicar el cambio se debe comprobar que el acceso mediante claves funcione correctamente.

**Medida 2: Restringir el acceso SSH de root**

En el mismo archivo de configuración:

```bash
PermitRootLogin no
```

Esto impide que la cuenta root pueda iniciar sesión directamente mediante SSH.

**Medida 3: Restringir las cuentas y el acceso de red**

Se recomienda revisar las cuentas que utilizan `*` en `/etc/shadow`, bloquear adecuadamente las cuentas que no deban autenticarse y limitar el acceso al puerto SSH mediante reglas de firewall o listas de direcciones IP autorizadas.

Después de modificar la configuración:

```bash
sshd -t
rc-service sshd restart
```

El primer comando comprueba la sintaxis de la configuración y el segundo reinicia el servicio SSH en Alpine Linux.

## 4. Actividad práctica: Reto Sherlock SSHole

### 4.1. Descripción del escenario

Se trabajó con un escenario forense en el que un servidor Linux contenerizado había sido comprometido mediante la vulnerabilidad SSHole.

El objetivo fue analizar los artefactos disponibles para identificar el acceso inicial, las acciones ejecutadas por el atacante y los posibles movimientos hacia otros sistemas de la red.

### 4.2. Análisis de evidencias

Los principales archivos que deben examinarse en la máquina son:

| Archivo | Información que permite investigar |
|---|---|
| `/var/log/messages` | Actividad del sistema y registros de autenticación |
| `/etc/shadow` | Estado de las contraseñas de las cuentas |
| `/home/adminsvc/.ash_history` | Comandos ejecutados por el usuario |
| `/root/.ash_history` | Actividad realizada con privilegios de root |
| `/home/adminsvc/scanreport.txt` | Resultados del reconocimiento de red |

### 4.3. Identificación del acceso inicial

Se debe revisar la información de autenticación para identificar conexiones SSH sospechosas, cuentas utilizadas y marcas temporales.

El objetivo es determinar si el atacante consiguió acceso mediante el bypass de autenticación de SSHole.

**Resultado:** pendiente de incorporar la evidencia extraída de los registros originales.

### 4.4. Identificación de la cuenta comprometida

Se debe examinar `/etc/shadow` para identificar las cuentas cuyo campo de contraseña presenta el valor `*`.

También se debe revisar el historial de comandos para determinar qué usuario fue utilizado durante la intrusión.

**Resultado:** pendiente de validación con los archivos originales.

### 4.5. Reconocimiento de la red interna

Se debe examinar el historial de comandos de la cuenta comprometida y el archivo `scanreport.txt`.

El propósito es identificar el comando utilizado para escanear la red accesible desde el servidor comprometido y localizar posibles sistemas internos de desarrollo.

**Resultado:** pendiente de incorporar el comando y los resultados del escaneo.

### 4.6. Exfiltración de información

Se debe investigar el historial de comandos para localizar transferencias de archivos hacia servidores externos.

Se debe identificar:

- Archivo extraído del sistema.
- Dirección URI de destino.
- Herramienta utilizada para realizar la transferencia.
- Posibles acciones de eliminación de rastros.

**Resultado:** pendiente de validar con los registros originales.


## 5. Conclusión

El laboratorio permitió estudiar una vulnerabilidad crítica en OpenSSH que demuestra cómo una interacción incorrecta entre componentes del sistema operativo puede provocar un bypass de autenticación.

También permitió abordar la importancia del análisis forense en incidentes de seguridad, utilizando registros del sistema, historiales de comandos y archivos de configuración para reconstruir las actividades de un atacante.

La revisión de estos artefactos es fundamental para identificar el acceso inicial, determinar el alcance de una intrusión, detectar movimientos laterales y reconocer posibles pérdidas de información.

Finalmente, se destaca la importancia de mantener los servicios actualizados, restringir los mecanismos de autenticación y aplicar medidas de defensa en profundidad para reducir la superficie de ataque.

## 6. Referencias

- OpenSSH: https://www.openssh.com/
- CVE-2026-123158: https://nvd.nist.gov/vuln/detail/CVE-2026-123158
- Alpine Linux: https://www.alpinelinux.org/
- National Cyber Security Centre Ireland: https://www.ncsc.gov.ie/
