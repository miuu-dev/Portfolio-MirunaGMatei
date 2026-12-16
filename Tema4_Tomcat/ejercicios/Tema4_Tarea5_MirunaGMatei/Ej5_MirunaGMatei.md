
# Tomcat: Configuración de seguridad en Tomcat
 
**Autora:** Miruna Georgiana Matei (Miuu)  
**Sistema Operativo:** Ubuntu 24.04 LTS  
**Servicio:** Apache Tomcat 10.1 (paquete `tomcat10`)  
 
---

## Configuración de seguridad en Tomcat

### 1. Roles y usuarios en `tomcat-users.xml`

Se definen los roles de acceso a las aplicaciones de administración y dos usuarios con permisos distintos:

```bash
sudo nano /etc/tomcat10/tomcat-users.xml
```

Dentro de `<tomcat-users>`, antes de la etiqueta de cierre:

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<role rolename="manager-status"/>
<user username="admin" password="Admin#Tomcat2026" roles="manager-gui,admin-gui"/>
<user username="consulta" password="Consulta#2026" roles="manager-status"/>
```

| Usuario | Roles | Permisos |
| :--- | :--- | :--- |
| `admin` | `manager-gui`, `admin-gui` | Interfaz web de Manager y de Host Manager. |
| `consulta` | `manager-status` | Solo la página de estado del servidor (`/manager/status`). |

```bash
sudo systemctl restart tomcat10
```

![Roles y usuarios añadidos](./imgs/captura1.jpg)

**Prueba de autenticación y de roles:**

```bash
# Sin credenciales: debe devolver 401
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/manager/html

# Credenciales incorrectas: 401
curl -s -o /dev/null -w "%{http_code}\n" -u admin:incorrecta http://localhost:8080/manager/html

# Usuario admin en el Manager: 200
curl -s -o /dev/null -w "%{http_code}\n" -u admin:1234 http://localhost:8080/manager/html

# Usuario consulta: estado permitido (200) y Manager denegado (403)
curl -s -o /dev/null -w "%{http_code}\n" -u consulta:1234 http://localhost:8080/manager/status
curl -s -o /dev/null -w "%{http_code}\n" -u consulta:1234 http://localhost:8080/manager/html
```

![Terminal con los cinco curl y sus códigos](./imgs/captura2.jpg)

### 2. Restricción de acceso al Manager por IP

En Ubuntu, el acceso al Manager se limita con una válvula `RemoteAddrValve` en su contexto:

```bash
sudo cat /etc/tomcat10/Catalina/localhost/manager.xml
```

```xml
<Valve className="org.apache.catalina.valves.RemoteAddrValve"
       allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
```

El atributo `allow` es una expresión regular con las IP permitidas. Por defecto solo admite `localhost`.

![Contenido de manager.xml con la válcula RemoteAddrValue](./imgs/captura3.jpg)

**Prueba de la restricción:** se cambia temporalmente `allow` por una IP que no sea la del cliente y se reinicia Tomcat:

```bash
sudo nano /etc/tomcat10/Catalina/localhost/manager.xml
# allow="10\.0\.0\.99"
sudo systemctl restart tomcat10
curl -s -o /dev/null -w "%{http_code}\n" -u admin:1234 http://localhost:8080/manager/html
```

El resultado es `403`: aunque las credenciales sean correctas, la IP de origen no está permitida. Después se restaura el valor original (o se añade la IP del equipo anfitrión, por ejemplo `|192\.168\.56\.1`) y se reinicia.

![Terminal con 403 con una IP no permitida](./imgs/captura4.jpg)

![Terminal con 200 con una IP permitida](./imgs/captura4.1.jpg)

### 3. Configuración de HTTPS (keystore y conector SSL)

**3.1. Creación del keystore con un certificado autofirmado**

```bash
sudo keytool -genkeypair -alias tomcat -keyalg RSA -keysize 2048 -validity 365 \
  -storetype PKCS12 -keystore /etc/tomcat10/keystore.p12 \
  -storepass 'Keystore#2026' \
  -dname "CN=localhost, OU=DAW, O=Practica Tomcat, C=ES" \
  -ext "SAN=dns:localhost,ip:127.0.0.1"

# Permisos: solo root y el grupo tomcat pueden leerlo
sudo chown root:tomcat /etc/tomcat10/keystore.p12
sudo chmod 640 /etc/tomcat10/keystore.p12

# Comprobación
sudo keytool -list -keystore /etc/tomcat10/keystore.p12 -storepass 'Keystore#2026'
```

![Terminal con al creación del keystore y el resultado de keytool -list](./imgs/captura5.jpg)

**3.2. Conector SSL en `server.xml`**

```bash
sudo nano /etc/tomcat10/server.xml
```

Se añade, justo después del conector HTTP del puerto 8080:

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="150" SSLEnabled="true">
  <SSLHostConfig>
    <Certificate certificateKeystoreFile="/etc/tomcat10/keystore.p12"
                 certificateKeystorePassword="Keystore#2026"
                 type="RSA" />
  </SSLHostConfig>
</Connector>
```

```bash
sudo systemctl restart tomcat10
sudo ss -tlnp | grep 8443
sudo ufw allow 8443/tcp
```

![Conector SSL añadido en 'server.xml'](./imgs/captura6.jpg)

![Salida de 'ss' con el peurto 8443 en escucha](./imgs/captura7.jpg)

### 4. Prueba de acceso autenticado por HTTPS

Desde terminal (`-k` acepta el certificado autofirmado):

```bash
curl -k -I https://localhost:8443/
curl -k -s -o /dev/null -w "%{http_code}\n" https://localhost:8443/manager/html
curl -k -s -o /dev/null -w "%{http_code}\n" -u admin:1234 https://localhost:8443/manager/html
```

Resultado esperado: sin credenciales `401`, con credenciales correctas `200`.

Desde el navegador:

1. Se accede a `https://localhost:8443/manager/html`.
2. El navegador avisa de que el certificado no es de confianza (es autofirmado). Se acepta la excepción.
3. Aparece el cuadro de autenticación y se introducen `admin` y su contraseña.
4. Se muestra la página del Manager con las aplicaciones desplegadas.

![Navegador con el aviso del certificado y la barra de direcciones](./imgs/captura8.jpg)

![Cuadro de autenticación solicitando usuario y contraseña](./imgs/captura9.jpg)

![Página del Manager tras iniciar sesión](./imgs/captura10.jpg)

![Terminal con los curl por HTTPS](./imgs/captura11.jpg)

### 5. Security Manager (opcional)

El Security Manager de Java restringe lo que el código de las aplicaciones puede hacer (leer archivos, abrir conexiones, etc.) mediante ficheros de política (`/etc/tomcat10/policy.d/`). En Ubuntu se activa en `/etc/default/tomcat10`:

```bash
sudo nano /etc/default/tomcat10
# Añadir o descomentar:
TOMCAT_SECURITY=yes

sudo systemctl restart tomcat10
sudo systemctl status tomcat10
ps -ef | grep java.security.manager
```

![Fichero tomcat1' con TOMCAT_SECURITY=yes](./imgs/captura12.1.jpg)

![Reinicio y estado de tomcat10](./imgs/captura12.2.jpg)

![Proceso Java con el parámetro del Security Manager](./imgs/captura12.3.jpg)

Nota: el Security Manager está obsoleto en las versiones recientes de Java, y con Java 21 puede impedir el arranque de Tomcat o requerir ajustes. Si falla, se vuelve a `TOMCAT_SECURITY=no` y se reinicia el servicio.

### 6. Conclusiones

- **Autenticación y autorización:** `tomcat-users.xml` define quién accede y con qué rol; un usuario con `manager-status` no puede entrar en la interfaz del Manager.
- **Restricción por origen:** `RemoteAddrValve` añade una segunda barrera, de modo que no basta con tener credenciales válidas.
- **Cifrado:** el conector SSL con keystore protege las credenciales en tránsito, que por HTTP viajan en claro.
- **Mejoras para producción:** certificado de una CA reconocida, contraseñas almacenadas con hash (`digest.sh`) y no exponer el puerto 8080 al exterior.