
# Tomcat: Herramientas de administración – Manager y Host Manager
 
**Autora:** Miruna Georgiana Matei (Miuu)  
**Sistema Operativo:** Ubuntu 24.04 LTS  
**Servicio:** Apache Tomcat 10.1 (paquete `tomcat10`)  
 
---

## Herramientas de administración: Manager y Host Manager

### 1. Acceso a las interfaces

Ambas herramientas son aplicaciones web incluidas en el paquete `tomcat10-admin`. Se accede desde el navegador con un usuario definido en `/etc/tomcat10/tomcat-users.xml`:

| Herramienta | URL | Rol necesario |
| :--- | :--- | :--- |
| Manager | `http://localhost:8080/manager/html` | `manager-gui` |
| Host Manager | `http://localhost:8080/host-manager/html` | `admin-gui` |

También se puede acceder por HTTPS en `https://localhost:8443/manager/html`.

```bash
# Comprobación rápida desde terminal (200 = acceso correcto)
curl -s -o /dev/null -w "%{http_code}\n" -u admin:1234 http://localhost:8080/manager/html
curl -s -o /dev/null -w "%{http_code}\n" -u admin:1234 http://localhost:8080/host-manager/html
```

![Cuadro de autenticación del navegador](./imgs/captura1.jpg)

![Página principal del Manager](./imgs/captura2.jpg)

![Página principal del Host Manager](./imgs/captura3.jpg)

---

### 2. Ficha de Tomcat Manager

| Campo | Descripción |
| :--- | :--- |
| **Nombre** | Tomcat Web Application Manager |
| **Finalidad** | Gestionar el ciclo de vida de las aplicaciones web desplegadas en un host, sin reiniciar el servidor. |
| **URL** | `/manager/html` (interfaz gráfica) |
| **Ubicación en Ubuntu** | Aplicación en `/usr/share/tomcat10-admin/manager`, cargada mediante el contexto `/etc/tomcat10/Catalina/localhost/manager.xml` |
| **Roles de acceso** | `manager-gui` (interfaz HTML), `manager-status` (solo estado), `manager-script` (interfaz de texto `/manager/text`), `manager-jmx` (`/manager/jmxproxy`) |
| **Restricción adicional** | `RemoteAddrValve` en `manager.xml`: por defecto solo permite acceso desde `localhost` |

**Funciones principales:**

| Función | Qué hace |
| :--- | :--- |
| **Listar aplicaciones** | Muestra la ruta (*path*), el nombre, si está en ejecución y el número de sesiones activas de cada aplicación. |
| **Desplegar (*Deploy*)** | Instala una aplicación nueva, de dos formas: indicando una ruta de contexto y un WAR o directorio que ya está en el servidor, o subiendo un archivo WAR desde el equipo del usuario. |
| **Parar (*Stop*)** | Detiene la aplicación sin eliminarla: sigue desplegada, pero no atiende peticiones. |
| **Arrancar (*Start*)** | Vuelve a poner en marcha una aplicación detenida. |
| **Recargar (*Reload*)** | Reinicia la aplicación para cargar cambios en sus clases o en `WEB-INF/web.xml`, sin reiniciar Tomcat. |
| **Replegar (*Undeploy*)** | Elimina la aplicación del servidor y **borra su directorio** en `webapps`. |
| **Expirar sesiones** | Cierra las sesiones que llevan inactivas más de un número de minutos indicado. |
| **Diagnóstico** | *Find leaks* (búsqueda de fugas de memoria de las aplicaciones) y consulta de la configuración TLS. |
| **Información del servidor** | Versión de Tomcat, versión de Java, sistema operativo, nombre del host y dirección IP. |
| **Estado del servidor** | Enlace a `/manager/status` con memoria, hilos y peticiones por conector. |

**Observaciones de seguridad:** es una herramienta muy potente, ya que permite ejecutar código subiendo un WAR. Debe protegerse con contraseñas seguras, restricción por IP y, preferiblemente, HTTPS. No se debe detener ni replegar la propia aplicación `/manager`.

---

### 3. Ficha de Tomcat Host Manager

| Campo | Descripción |
| :--- | :--- |
| **Nombre** | Tomcat Virtual Host Manager |
| **Finalidad** | Crear, gestionar y eliminar hosts virtuales de Tomcat sin editar `server.xml` ni reiniciar el servidor. |
| **URL** | `/host-manager/html` (interfaz gráfica) |
| **Ubicación en Ubuntu** | Aplicación en `/usr/share/tomcat10-admin/host-manager`, cargada mediante `/etc/tomcat10/Catalina/localhost/host-manager.xml` |
| **Roles de acceso** | `admin-gui` (interfaz HTML), `admin-script` (interfaz de texto `/host-manager/text`) |
| **Restricción adicional** | `RemoteAddrValve` en `host-manager.xml`, igual que en el Manager |

**Funciones principales:**

| Función | Qué hace |
| :--- | :--- |
| **Listar hosts** | Muestra los hosts virtuales definidos en el *Engine* (por defecto, `localhost`). |
| **Añadir host virtual** | Crea un host nuevo indicando: nombre, alias, directorio base de aplicaciones (`App base`), y opciones como `AutoDeploy`, `DeployOnStartup`, `DeployXML`, `UnpackWARs` y `Manager App` (añade el Manager al nuevo host). |
| **Arrancar / Parar** | Activa o desactiva un host sin eliminarlo. |
| **Eliminar** | Quita el host virtual del Engine. |
| **Guardar configuración (*Persist*)** | Escribe en `server.xml` los hosts creados. Sin esto, un host creado desde la interfaz se pierde al reiniciar Tomcat. |

**Observaciones:** el host `localhost` no se puede eliminar desde esta herramienta. Un host virtual necesita además que el nombre se resuelva (DNS o `/etc/hosts`).

---

### 4. Comparativa

| Aspecto | Manager | Host Manager |
| :--- | :--- | :--- |
| Elemento que administra | Aplicaciones (*Context*) | Hosts virtuales (*Host*) |
| Nivel en la jerarquía | Dentro de un Host | Dentro del Engine |
| Rol principal | `manager-gui` | `admin-gui` |
| Acciones típicas | Desplegar, parar, arrancar, recargar, replegar | Crear, parar, arrancar, eliminar hosts |

---

### 5. Demostración práctica

#### 5.1. Despliegue, parada, recarga y repliegue con el Manager

1. En `http://localhost:8080/manager/html` debes ir a **Desplegar → Archivo WAR a desplegar**, se selecciona `hola.war` y se pulsa **Desplegar**. La aplicación `/hola` aparece en la lista con estado *Running*.

   > 📸 **[CAPTURA 4 AQUÍ]:** Sección de despliegue con el WAR seleccionado y la aplicación `/hola` ya en la lista.
   ![Sección de despliegue con el WAR seleccionado y la aplicación /hola en la lista](./imgs/captura4.jpg)

2. Se pulsa **Parar** en `/hola`. Su estado pasa a *Stopped*, y al acceder a `http://localhost:8080/hola/` se obtiene un error 404.

   ![Aplicacion /hola parado](./imgs/captura5.jpg)

3. Se pulsa **Arrancar**. La aplicación vuelve a responder.
4. Se pulsa **Recargar**. La aplicación se reinicia sin afectar a las demás.

   ![Aplicación /hola en ejecución nuevamente](./imgs/captura6.jpg)

5. Se pulsa **Replegar**, tras lo cual la aplicación desaparece de la lista. Se comprueba en terminal:

   ```bash
   ls /var/lib/tomcat10/webapps/
   ```

   ![Lista de aplicaciones sin /hola y ls en webapps sin hola.war y hola/](./imgs/captura7.jpg)

6. Se consulta **Estado completo del servidor** (`/manager/status`).

   > 📸 **[CAPTURA 8 AQUÍ]:** Página de estado del servidor con memoria y conectores.
   ![Página de estado del servidor con memoria y conectores](./imgs/captura8.jpg)

#### 5.2. Creación de un host virtual con el Host Manager

Se prepara el directorio de aplicaciones y un contenido de prueba para el nuevo host:

```bash
sudo mkdir -p /var/lib/tomcat10/miweb/ROOT
echo "<h1>Host virtual miweb.local en Tomcat</h1>" | sudo tee /var/lib/tomcat10/miweb/ROOT/index.html
sudo chown -R tomcat:tomcat /var/lib/tomcat10/miweb

# Resolución del nombre en la máquina virtual
echo "127.0.0.1 miweb.local" | sudo tee -a /etc/hosts
```

En **Add Virtual Host** del Host Manager se rellena:

| Campo | Valor |
| :--- | :--- |
| Name | `miweb.local` |
| App base | `miweb` |
| AutoDeploy | marcado |
| DeployOnStartup | marcado |
| UnpackWARs | marcado |

![Formulario con los datos rellenados](./imgs/captura9.jpg)

Tras pulsar **Add**, `miweb.local` aparece en la lista de hosts. Se comprueba el acceso:

```bash
curl http://miweb.local:8080/
```

![Host Manager con miweb.local en la lista](./imgs/captura10.jpg)

![Navegador con miweb.local](./imgs/captura11.jpg)

![Curl con miweb.local](./imgs/captura11.1.jpg)

Por último, se prueba **Persist configuration** (para guardar el host en `server.xml`) o se elimina el host con **Remove**.

![Probando Persist configuration](./imgs/captura12.jpg)

---

### 6. Conclusiones

- **Manager** administra las aplicaciones de un host (despliegue, parada, recarga y repliegue) y **Host Manager** administra los propios hosts virtuales.
- Ambas funcionan como aplicaciones web de Tomcat, protegidas por roles de `tomcat-users.xml` y por una válvula de restricción de IP en su contexto.
- Permiten gestionar el servidor sin reiniciarlo, pero su exposición debe limitarse por el riesgo que supone que se use un WAR malicioso.