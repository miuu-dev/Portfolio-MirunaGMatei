
# Tomcat: Despliegue simple de una aplicación web
 
**Autora:** Miruna Georgiana Matei (Miuu)  
**Sistema Operativo:** Ubuntu 24.04 LTS  
**Servicio:** Apache Tomcat 10.1 (paquete `tomcat10`)  
 
---

## Despliegue simple de una aplicación web en Tomcat

### 1. Generación del archivo WAR (Hello World JSP)

Un WAR es un archivo comprimido con la estructura de una aplicación web. Se crea una aplicación mínima con un único JSP:

```bash
# Instalar la herramienta jar (si no está disponible)
sudo apt install default-jdk-headless -y

# Crear la estructura de la aplicación
mkdir -p ~/hola/WEB-INF
cd ~/hola

# Crear la página JSP
cat > index.jsp <<'EOF'
<%@ page contentType="text/html; charset=UTF-8" %>
<html>
  <head><title>Hola Tomcat</title></head>
  <body>
    <h1>Hello World desde Tomcat 10</h1>
    <p>Fecha y hora del servidor: <%= new java.util.Date() %></p>
  </body>
</html>
EOF

# Empaquetar como WAR
jar -cvf ../hola.war *
ls -l ~/hola.war
```

![Crear página JSP](./imgs/captura1.jpg)

### 2. Despliegue del WAR en `webapps`

Antes de copiar el archivo, se abre una segunda terminal para seguir el registro de Tomcat:

```bash
sudo tail -f /var/log/tomcat10/catalina.out
```

En la primera terminal se copia el WAR a la carpeta `webapps` de la instalación (`/var/lib/tomcat10/webapps`):

```bash
sudo cp ~/hola.war /var/lib/tomcat10/webapps/
sudo chown tomcat:tomcat /var/lib/tomcat10/webapps/hola.war
ls -l /var/lib/tomcat10/webapps/
```

Pasados unos segundos, Tomcat desempaqueta el WAR y aparece una nueva carpeta `hola/` junto al archivo `hola.war`:

```bash
ls -l /var/lib/tomcat10/webapps/
ls -l /var/lib/tomcat10/webapps/hola/
```
![Terminal con el registro](./imgs/captura2.jpg)

![Terminal mostrando hola.war y la carpeta hola/](./imgs/captura3.jpg)

### 3. Qué hace Tomcat internamente durante el despliegue automático

El despliegue automático depende del atributo `autoDeploy="true"` del elemento `<Host>` de `server.xml`. Los pasos son:

1. **Detección.** El `Host` ejecuta periódicamente un proceso en segundo plano (`HostConfig`) que revisa el directorio `appBase` (`webapps`). Al detectar un `hola.war` nuevo, inicia su despliegue.
2. **Desempaquetado.** Como `unpackWARs="true"`, descomprime el WAR en la carpeta `webapps/hola/`.
3. **Creación del contexto.** Crea un `Context` para la aplicación. Su ruta (`/hola`) se toma del nombre del archivo.
4. **Lectura de la configuración.** Combina la configuración global (`conf/context.xml` y `conf/web.xml`) con la propia de la aplicación (`META-INF/context.xml` y `WEB-INF/web.xml`, si existen).
5. **Arranque de la aplicación.** El contexto se inicia: carga las clases y librerías de `WEB-INF`, inicializa listeners, filtros y servlets, y queda registrado en el `Host`.
6. **Disponibilidad.** Coyote ya puede enrutar las peticiones a `/hola` hacia esa aplicación a través de Catalina.
7. **Compilación del JSP (primera petición).** Cuando se accede por primera vez a `index.jsp`, **Jasper** lo traduce a un servlet Java, lo compila y guarda el resultado en el directorio `work` (`/var/cache/tomcat10`). Las siguientes peticiones reutilizan el servlet compilado.

Se puede comprobar la compilación de Jasper con:

```bash
sudo find /var/cache/tomcat10 -path "*hola*" -name "*.java"
```
![Terminal con la salida find](./imgs/captura4.jpg)

### 4. Acceso a la aplicación y evidencia

Desde el navegador de la máquina virtual (o con `http://IP_DE_LA_VM:8080/hola/` desde fuera):

```
http://localhost:8080/hola/
```

También se puede comprobar desde terminal:

```bash
curl http://localhost:8080/hola/
```
![Navegador mostrando 'Hello World' desde tomcat10](./imgs/captura5.jpg)

Opcionalmente, la aplicación aparece también en el Manager (`http://localhost:8080/manager/html`) con la ruta `/hola` y estado *Running*.

![Manager mostrando la aplicación /hola en ejecución](./imgs/captura6.jpg)