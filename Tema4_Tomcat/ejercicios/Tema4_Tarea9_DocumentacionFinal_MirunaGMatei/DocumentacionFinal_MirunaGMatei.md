
# Tomcat: Documentación Final

**Autora:** Miruna Georgiana Matei (Miuu)  
**Sistema Operativo:** Ubuntu 24.04 LTS  
**Servicio:** Apache Tomcat 10.1 (paquete `tomcat10`)  
 
---


# Apache Tomcat en Ubuntu: documentación final

## Índice

1. Introducción y entorno
2. Arquitectura básica de Tomcat
3. Configuración del servidor
4. Integración con servidor web (Apache)
5. Seguridad aplicada
6. Pruebas de rendimiento
7. Recomendaciones de administración
8. Despliegue en contenedores (Docker)
9. Conclusiones
10. Referencias

---

## 1. Introducción y entorno

Apache Tomcat es un contenedor de servlets y servidor de aplicaciones web Java. Implementa las especificaciones de Jakarta Servlet y Jakarta Server Pages (JSP), y se usa para ejecutar aplicaciones web empaquetadas como archivos WAR.

Este documento recoge la instalación, configuración, aseguramiento, pruebas y despliegue de Tomcat realizados durante la práctica.

| Elemento | Valor |
| :--- | :--- |
| Sistema operativo | Ubuntu 24.04 (máquina virtual) |
| Tomcat nativo | Tomcat 10 (paquetes `tomcat10` y `tomcat10-admin`, instalados con `apt`) |
| Servidor web | Apache HTTP Server 2 (`apache2`) |
| Contenedores | Docker, imagen oficial `tomcat` |
| Aplicación de prueba | `hola.war` (JSP "Hello World") |

Las versiones exactas se obtienen con:

```bash
lsb_release -d
sudo /usr/share/tomcat10/bin/version.sh
apache2 -v
docker --version
```

![Terminal con las versiones del sistema, Tomcat, Apache y Docker](./imgs/captura1.jpg)

---

## 2. Arquitectura básica de Tomcat

### 2.1. Componentes principales

| Componente | Función | Ubicación en Ubuntu (`apt`) |
| :--- | :--- | :--- |
| **Coyote** | Conector HTTP: escucha en un puerto (8080), recibe las peticiones y las convierte en objetos `Request`/`Response`. | Configurado en `/etc/tomcat10/server.xml` (`<Connector>`) |
| **Catalina** | Contenedor de servlets: núcleo de Tomcat. Gestiona el ciclo de vida de las aplicaciones y enruta las peticiones. | `/usr/share/tomcat10/lib/catalina.jar` |
| **Jasper** | Motor de JSP: traduce las páginas `.jsp` a servlets Java y las compila. | `/usr/share/tomcat10/lib/jasper.jar`; resultado en `/var/cache/tomcat10` |
| **Manager** | Aplicación web para desplegar, parar, recargar y replegar aplicaciones. | `/usr/share/tomcat10-admin/manager` |
| **Host Manager** | Aplicación web para crear y gestionar hosts virtuales. | `/usr/share/tomcat10-admin/host-manager` |

### 2.2. Jerarquía de contenedores de Catalina

```
Server
 └── Service (Catalina)
      ├── Connector (Coyote, puerto 8080)
      └── Engine
           └── Host (localhost, appBase = webapps)
                └── Context (una por aplicación, p. ej. /hola)
                     └── Wrapper (servlet)
```

### 2.3. Estructura de directorios

| Directorio | Contenido | Ruta en Ubuntu (`apt`) |
| :--- | :--- | :--- |
| `bin` | Scripts de arranque y parada | `/usr/share/tomcat10/bin` |
| `lib` | Librerías JAR compartidas | `/usr/share/tomcat10/lib` |
| `conf` | Archivos de configuración | `/etc/tomcat10` (enlace desde `/var/lib/tomcat10/conf`) |
| `webapps` | Aplicaciones desplegadas | `/var/lib/tomcat10/webapps` |
| `logs` | Registros | `/var/log/tomcat10` |
| `work` | Código generado por Jasper | `/var/cache/tomcat10` |

En Ubuntu, `CATALINA_HOME` es `/usr/share/tomcat10` y `CATALINA_BASE` es `/var/lib/tomcat10`.

### 2.4. Flujo interno de una petición

1. El cliente envía una petición HTTP al puerto 8080 y la recibe **Coyote**.
2. Coyote la convierte en `Request`/`Response` y la pasa al **Engine** de Catalina.
3. El Engine elige el **Host** según el nombre de dominio, el Host elige el **Context** según la ruta y el Context elige el **servlet** según el mapeo de `web.xml`.
4. Si se trata de un JSP, **Jasper** lo compila a servlet la primera vez.
5. El servlet genera la respuesta, que vuelve por Coyote al cliente.

### 2.5. Despliegue automático de una aplicación

El `Host` tiene `autoDeploy="true"` y `unpackWARs="true"`. Al copiar un WAR en `webapps`, Tomcat:

1. Detecta el archivo en el análisis periódico del directorio.
2. Lo desempaqueta en `webapps/<nombre>/`.
3. Crea un `Context` con la ruta `/<nombre>`.
4. Combina la configuración global (`context.xml`, `web.xml`) con la de la aplicación.
5. Arranca el contexto: carga clases, listeners, filtros y servlets.
6. Queda disponible para Coyote. Jasper compila los JSP en la primera petición.

```bash
sudo cp ~/hola.war /var/lib/tomcat10/webapps/
sudo tail -f /var/log/tomcat10/catalina.out
curl -I http://localhost:8081/hola/
```

![Registro del despliegue de hola.war en catalina.out y verificación de respuesta HTTP 200](./imgs/captura2.jpg)

---

## 3. Configuración del servidor

### 3.1. Archivos clave (`/etc/tomcat10`)

| Archivo | Función | Elementos configurables |
| :--- | :--- | :--- |
| `server.xml` | Configuración principal: estructura del servidor. Se lee al arrancar. | `Server`, `Listener`, `Service`, `Connector`, `Engine`, `Realm`, `Host`, `Valve` |
| `web.xml` | Descriptor de despliegue **global**, para todas las aplicaciones. | Servlets por defecto (`default`, `jsp`), `mime-mapping`, `welcome-file-list`, `session-config`, filtros, páginas de error |
| `tomcat-users.xml` | Usuarios, contraseñas y roles. | `<role>`, `<user>` |
| `context.xml` | Configuración **por defecto del contexto** de las aplicaciones. | `WatchedResource`, `Resource` (JNDI/JDBC), `Manager` (sesiones), `Valve` |

### 3.2. Dependencias entre archivos

```mermaid
flowchart TD
    S["server.xml<br/>Estructura y arranque"]
    U["tomcat-users.xml<br/>Usuarios y roles"]
    C["context.xml<br/>Contexto por defecto"]
    W["web.xml<br/>Descriptor global"]
    A["Aplicaciones (webapps/)"]
    AW["WEB-INF/web.xml<br/>de la aplicación"]
    AC["META-INF/context.xml<br/>de la aplicación"]

    S -->|"UserDatabase carga y Realm autentica"| U
    S -->|"Host (appBase) despliega"| A
    S -->|"Cada Context lee"| C
    C -->|"WatchedResource vigila"| W
    W -->|"Configuración base heredada"| A
    AW -->|"Amplía o sobrescribe"| W
    AC -->|"Amplía o sobrescribe"| C
    U -.->|"Roles exigidos en security-constraint"| AW
```

Resumen: `server.xml` es el eje. Carga `tomcat-users.xml` a través del recurso `UserDatabase` y despliega las aplicaciones, a las que se aplican `context.xml` y `web.xml` globales, que cada aplicación puede ampliar o sobrescribir con los suyos.

### 3.3. Conector HTTP (parámetros relevantes)

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />
```

| Parámetro | Defecto | Función |
| :--- | :--- | :--- |
| `maxThreads` | 200 | Máximo de hilos que procesan peticiones a la vez. |
| `minSpareThreads` | 10 | Hilos preparados para absorber picos. |
| `acceptCount` | 100 | Cola de conexiones cuando todos los hilos están ocupados. |
| `maxConnections` | 8192 | Máximo de conexiones aceptadas a la vez. |
| `connectionTimeout` | 20000 ms | Espera máxima de la petición tras conectar. |
| `keepAliveTimeout` | = `connectionTimeout` | Tiempo que se mantiene una conexión persistente. |

Los cambios en `server.xml` y `tomcat-users.xml` requieren reiniciar el servicio:

```bash
sudo systemctl restart tomcat10
```

---

## 4. Integración con servidor web (Apache)

Apache actúa como punto de entrada (puerto 80) y reenvía a Tomcat (puerto 8080) las peticiones de la aplicación.

### 4.1. Método elegido: reverse proxy HTTP

| Método | Descripción | Observaciones |
| :--- | :--- | :--- |
| **Reverse proxy HTTP** (`mod_proxy_http`) | Apache reenvía las peticiones a Tomcat por HTTP. | No requiere cambios en `server.xml`. Es el método elegido. |
| **Conector AJP** (`mod_proxy_ajp`) | Comunicación por el protocolo binario AJP (puerto 8009). | Desactivado por defecto en Tomcat por seguridad (vulnerabilidad *Ghostcat*) y requiere un secreto compartido. |

### 4.2. Configuración

```bash
sudo apt install apache2 -y
sudo a2enmod proxy proxy_http
sudo nano /etc/apache2/conf-available/tomcat-proxy.conf
```

```apache
ProxyPreserveHost On
ProxyPass        /hola http://localhost:8080/hola
ProxyPassReverse /hola http://localhost:8080/hola
```

```bash
sudo a2enconf tomcat-proxy
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### 4.3. Verificación

```bash
curl -I http://localhost:8080/hola/   # directo a Tomcat
curl -I http://localhost/hola/        # a través de Apache (cabecera Server: Apache)
```

Flujo: `Cliente ──(80)──> Apache ──(proxy HTTP, 8080)──> Tomcat ──> aplicación /hola`

![Configuración de tomcat-proxy.conf, verificación con curl directo y vía Apache, y aplicación en localhost/hola/](./imgs/captura3.jpg)

---

## 5. Seguridad aplicada

### 5.1. Usuarios y roles (`tomcat-users.xml`)

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<role rolename="manager-status"/>
<user username="admin" password="********" roles="manager-gui,admin-gui"/>
<user username="consulta" password="********" roles="manager-status"/>
```

| Usuario | Roles | Permisos |
| :--- | :--- | :--- |
| `admin` | `manager-gui`, `admin-gui` | Manager y Host Manager. |
| `consulta` | `manager-status` | Solo la página de estado del servidor. |

### 5.2. Restricción de acceso al Manager por IP

La válvula `RemoteAddrValve` del contexto de Manager (`/etc/tomcat10/Catalina/localhost/manager.xml`) solo permite por defecto el acceso desde `localhost`:

```xml
<Valve className="org.apache.catalina.valves.RemoteAddrValve"
       allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
```

### 5.3. HTTPS con keystore y conector SSL

```bash
sudo keytool -genkeypair -alias tomcat -keyalg RSA -keysize 2048 -validity 365 \
  -storetype PKCS12 -keystore /etc/tomcat10/keystore.p12 -storepass '********' \
  -dname "CN=localhost, OU=DAW, O=Practica Tomcat, C=ES" \
  -ext "SAN=dns:localhost,ip:127.0.0.1"
sudo chown root:tomcat /etc/tomcat10/keystore.p12
sudo chmod 640 /etc/tomcat10/keystore.p12
```

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="150" SSLEnabled="true">
  <SSLHostConfig>
    <Certificate certificateKeystoreFile="/etc/tomcat10/keystore.p12"
                 certificateKeystorePassword="********"
                 type="RSA" />
  </SSLHostConfig>
</Connector>
```

Se usa el puerto 8443 para no coincidir con el 443 de Apache. El certificado es autofirmado, por lo que el navegador muestra un aviso que hay que aceptar.

### 5.4. Prueba de acceso autenticado

| Prueba | Resultado esperado |
| :--- | :--- |
| `/manager/html` sin credenciales | `401` |
| `/manager/html` con credenciales incorrectas | `401` |
| `/manager/html` con `admin` | `200` |
| `/manager/status` con `consulta` | `200` |
| `/manager/html` con `consulta` | `403` (rol insuficiente) |
| `/manager/html` con `admin` desde una IP no permitida | `403` |
| `https://localhost:8443/manager/html` con `admin` | `200`, con la conexión cifrada |

```bash
curl -s -o /dev/null -w "%{http_code}\n" -u admin:CONTRASEÑA http://localhost:8080/manager/html
curl -k -s -o /dev/null -w "%{http_code}\n" -u admin:CONTRASEÑA https://localhost:8443/manager/html
```

### 5.5. Security Manager (opcional)

El Security Manager de Java restringe las operaciones del código de las aplicaciones mediante políticas (`/etc/tomcat10/policy.d/`). En Ubuntu se activa con `TOMCAT_SECURITY=yes` en `/etc/default/tomcat10`. Está obsoleto en las versiones recientes de Java y puede impedir el arranque con Java 21, por lo que debe probarse con cuidado.

![Roles y usuarios configurados en tomcat-users.xml](../Tema4_Tarea5_MirunaGMatei/imgs/captura6.jpg)

![Terminal con las pruebas de autenticación mediante curl devolviendo los códigos 401, 200 y 403](../Tema4_Tarea5_MirunaGMatei/imgs/captura7.jpg)

![Creación del keystore PKCS12 y verificación del certificado con keytool -list](../Tema4_Tarea5_MirunaGMatei/imgs/captura8.jpg)

![Configuración del conector SSL/HTTPS en el puerto 8443 dentro de server.xml](../Tema4_Tarea5_MirunaGMatei/imgs/captura9.jpg)

![Acceso cifrado por HTTPS al Manager en https://localhost:8443/manager/html desde el navegador](../Tema4_Tarea5_MirunaGMatei/imgs/captura10.jpg)

![Comprobación del acceso por HTTPS mediante curl en el puerto 8443](../Tema4_Tarea5_MirunaGMatei/imgs/captura11.jpg)

---

## 6. Pruebas de rendimiento

### 6.1. Herramientas y metodología

- **`curl`** para las pruebas funcionales y las peticiones en paralelo (`--parallel`).
- **ApacheBench** (`ab`, del paquete `apache2-utils`) para las pruebas de carga.

En cada configuración: se edita `server.xml`, se reinicia Tomcat, se hace una petición de calentamiento (para que Jasper compile el JSP) y se ejecutan las mismas pruebas.

```bash
ulimit -n 4096
ab -n 200 -c 10 http://localhost:8080/hola/ > /dev/null
ab -n 10000 -c 100 -r http://localhost:8080/hola/ | tee ~/pruebas/NOMBRE_c100.txt
ab -n 10000 -c 500 -r http://localhost:8080/hola/ | tee ~/pruebas/NOMBRE_c500.txt
```

### 6.2. Configuraciones comparadas

| Configuración | `maxThreads` | `minSpareThreads` | `acceptCount` | `connectionTimeout` | Otros |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A: defecto** | 200 | 10 | 100 | 20000 ms | |
| **B: limitada** | 10 | 5 | 5 | 20000 ms | Provoca un cuello de botella |
| **C: ajustada** | 300 | 50 | 200 | 10000 ms | `keepAliveTimeout=15000`, `maxKeepAliveRequests=200` |

### 6.3. Resultados

*(Sustituir por los valores obtenidos con `ab`.)*

| Métrica | A c=100 | B c=100 | C c=100 | A c=500 | B c=500 | C c=500 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Peticiones por segundo | | | | | | |
| Tiempo medio por petición (ms) | | | | | | |
| Percentil 95 (ms) | | | | | | |
| Peticiones fallidas | | | | | | |

### 6.4. Análisis

*(Completar con los datos reales.)*

- La configuración B (…) mostró el efecto de limitar los hilos y la cola: (…).
- La configuración C frente a la A (…): (mejora / diferencia pequeña) de (…) en peticiones por segundo.
- Con una aplicación muy ligera, el límite real suele ser la CPU de la máquina virtual, ya que `ab` y Tomcat comparten recursos.
- Los resultados varían entre ejecuciones, por lo que se repitió cada prueba.

![Salida de ApacheBench (ab) con concurrencia c=100 y c=500 en la configuración por defecto](../Tema4_Tarea7_MirunaGMatei/imgs/captura12.jpg)

![Salida de ApacheBench (ab) con concurrencia c=500 en la configuración limitada mostrando la degradación](../Tema4_Tarea7_MirunaGMatei/imgs/captura13.jpg)

![Salida de ApacheBench (ab) con concurrencia c=100 y c=500 en la configuración ajustada](../Tema4_Tarea7_MirunaGMatei/imgs/captura14.jpg)

![Resumen comparativo de métricas extraído de los ficheros de resultados de ApacheBench](../Tema4_Tarea7_MirunaGMatei/imgs/captura15.jpg)

---

## 7. Recomendaciones de administración

### 7.1. Herramientas de administración

| Herramienta | URL | Rol | Funciones |
| :--- | :--- | :--- | :--- |
| **Manager** | `/manager/html` | `manager-gui` | Listar, desplegar, parar, arrancar, recargar y replegar aplicaciones; expirar sesiones; estado del servidor. |
| **Host Manager** | `/host-manager/html` | `admin-gui` | Crear, parar, arrancar y eliminar hosts virtuales; guardar la configuración (*Persist*). |

### 7.2. Comandos habituales

| Tarea | Comando |
| :--- | :--- |
| Estado, arranque, parada y reinicio | `sudo systemctl status\|start\|stop\|restart tomcat10` |
| Arranque automático | `sudo systemctl enable tomcat10` |
| Registro principal | `sudo tail -f /var/log/tomcat10/catalina.out` |
| Registro del servicio | `sudo journalctl -u tomcat10 -n 50` |
| Puertos en escucha | `sudo ss -tlnp \| grep -E "8080\|8443"` |
| Despliegue de una aplicación | `sudo cp app.war /var/lib/tomcat10/webapps/` |

### 7.3. Buenas prácticas

- **Seguridad**
  - Usar contraseñas robustas y roles con el mínimo privilegio (por ejemplo, `manager-status` para consulta).
  - Mantener la restricción por IP del Manager y del Host Manager, y acceder a ellos por HTTPS.
  - No exponer el puerto 8080 al exterior: publicar solo Apache (80/443) y limitar el resto con el cortafuegos (`ufw`).
  - Usar un certificado de una CA reconocida en producción, y almacenar las contraseñas con hash (`digest.sh`).
  - Ejecutar Tomcat con un usuario sin privilegios (en `apt`, el usuario `tomcat`).
- **Configuración**
  - Hacer una copia de seguridad de `/etc/tomcat10` antes de cualquier cambio.
  - Modificar un parámetro cada vez y reiniciar y comprobar el registro tras cada cambio.
  - Ajustar la memoria de Java en `/etc/default/tomcat10` (`JAVA_OPTS`, por ejemplo `-Xms256m -Xmx512m`) según los recursos.
- **Mantenimiento**
  - Aplicar las actualizaciones de seguridad (`sudo apt update && sudo apt upgrade`).
  - Revisar periódicamente los registros y controlar su tamaño con rotación (`logrotate`).
  - Eliminar las aplicaciones y los contextos que no se usen.
- **Rendimiento**
  - Dimensionar `maxThreads`, `acceptCount` y los tiempos de espera según la carga esperada, y volver a medir tras cada ajuste.
  - Dejar el contenido estático al servidor web y la parte dinámica a Tomcat.
- **Operaciones**
  - Hacer copias de seguridad de `webapps` y de los datos de las aplicaciones.
  - Probar los cambios en un entorno de pruebas antes de pasarlos a producción.

---

## 8. Despliegue en contenedores (Docker)

### 8.1. Descarga y ejecución

```bash
docker pull tomcat:latest
mkdir -p ~/docker-tomcat/webapps && cp ~/hola.war ~/docker-tomcat/webapps/

docker run -d --name tomcat-docker -p 8081:8080 \
  -v ~/docker-tomcat/webapps:/usr/local/tomcat/webapps \
  tomcat:latest

docker logs tomcat-docker | grep -i -E "Deploying|Server startup"
curl -I http://localhost:8081/hola/
```

El puerto 8081 evita el conflicto con el Tomcat nativo (8080). En la imagen oficial, `webapps` está vacío (las aplicaciones por defecto están en `webapps.dist`), así que el volumen montado contiene solo la aplicación propia.

### 8.2. Imagen propia (Dockerfile)

```dockerfile
FROM tomcat:latest
COPY hola.war /usr/local/tomcat/webapps/
EXPOSE 8080
```

```bash
docker build -t tomcat-hola .
docker run -d --name tomcat-hola -p 8082:8080 tomcat-hola
```

### 8.3. Diferencias entre Tomcat nativo y en contenedor

| Aspecto | Nativo (Ubuntu, `apt`) | Contenedor (Docker) |
| :--- | :--- | :--- |
| Instalación | Paquete con Java como dependencia | Imagen con Tomcat y Java incluidos |
| Directorios | Repartidos (`/etc`, `/var/lib`, `/var/log`) | Todo en `/usr/local/tomcat` |
| Gestión | `systemctl` | `docker start/stop/restart` |
| Configuración | Ficheros en `/etc/tomcat10` | Variables de entorno, volúmenes o imagen propia |
| Registros | Ficheros en `/var/log/tomcat10` | Salida estándar (`docker logs`) |
| Red | Puertos del sistema | Puertos publicados con `-p` |
| Aislamiento | Comparte el sistema anfitrión | Aislado (*namespaces* y *cgroups*), con límites de recursos |
| Persistencia | En el sistema de archivos | Efímera: requiere volúmenes |
| Portabilidad | Depende de cada máquina | La misma imagen funciona en cualquier equipo con Docker |
| Actualización | `apt upgrade` | Nueva imagen y recrear el contenedor |

### 8.4. Despliegue en la nube (opcional)

El contenedor se ejecuta igual en una máquina virtual de AWS EC2, Azure o Google Cloud: se crea una VM Ubuntu, se abre en el cortafuegos el puerto 22 (solo a la IP propia) y el 80, se instala Docker y se lanza `docker run -p 80:8080 ...` con la aplicación. Al terminar se elimina la instancia para evitar costes.

![Terminal con docker pull completado](../Tema4_Tarea8_MirunaGMatei/imgs/captura1.jpg)

![Salida de docker images tomcat](../Tema4_Tarea8_MirunaGMatei/imgs/captura2.jpg)

![Terminal con docker run y docker ps](../Tema4_Tarea8_MirunaGMatei/imgs/captura3.jpg)

![Registro del contenedor con el despliegue de hola.war](../Tema4_Tarea8_MirunaGMatei/imgs/captura4.jpg)

![Navegador con la aplicación hola en el puerto 8081](../Tema4_Tarea8_MirunaGMatei/imgs/captura5.jpg)

![Contenido de webapps en el contenedor y en el anfitrión](../Tema4_Tarea8_MirunaGMatei/imgs/captura6.jpg)

![Versión de Tomcat, versión de Java y estructura de directorios](../Tema4_Tarea8_MirunaGMatei/imgs/captura7.jpg)

![Construcción de la imagen y acceso a la aplicación en el puerto 8082](../Tema4_Tarea8_MirunaGMatei/imgs/captura8.jpg)

---

## 9. Conclusiones

- Tomcat se estructura en componentes especializados: **Coyote** recibe las peticiones, **Catalina** las enruta por Engine, Host y Context hasta el servlet, y **Jasper** compila los JSP.
- La configuración se concentra en `/etc/tomcat10`. **`server.xml`** es el eje, y **`web.xml`** y **`context.xml`** actúan como valores globales que cada aplicación puede sobrescribir.
- Apache como *reverse proxy* separa el punto de entrada de la ejecución de las aplicaciones, y permite añadir HTTPS, control de acceso o balanceo en una sola capa.
- La seguridad se logra por capas: autenticación con roles, restricción por IP y cifrado con HTTPS.
- El rendimiento depende del dimensionamiento de hilos, cola y tiempos de espera, y de los recursos de la máquina. Conviene medir antes y después de cada ajuste.
- Docker permite desplegar Tomcat de forma rápida, portable y reproducible, a cambio de gestionar volúmenes, puertos y registros con sus propias herramientas.

---

## 10. Referencias

- Documentación oficial de Apache Tomcat 10.1: https://tomcat.apache.org/tomcat-10.1-doc/
- Imagen oficial de Tomcat en Docker Hub: https://hub.docker.com/_/tomcat
- Apache HTTP Server, módulo `mod_proxy`: https://httpd.apache.org/docs/2.4/mod/mod_proxy.html
- Apache HTTP Server, ApacheBench: https://httpd.apache.org/docs/2.4/programs/ab.html