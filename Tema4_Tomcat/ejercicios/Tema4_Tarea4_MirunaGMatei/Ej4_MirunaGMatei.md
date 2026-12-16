
# Tomcat: Integración Tomcat + Servidor web
 
**Autora:** Miruna Georgiana Matei (Miuu)  
**Sistema Operativo:** Ubuntu 24.04 LTS  
**Servicio:** Apache Tomcat 10.1 (paquete `tomcat10`)  
 
---

## Integración de Tomcat con Apache (reverse proxy)

### 1. Instalación de Apache

Primero se comprueba si Apache ya está instalado:

```bash
apache2 -v
```

Si no lo está, se instala y se verifica que el servicio está activo:

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl status apache2
sudo systemctl enable apache2
```

Apache escucha en el puerto `80` y Tomcat en el `8080`, por lo que no hay conflicto entre ambos.

```bash
curl -I http://localhost
sudo ss -tlnp | grep -E ":80 |:8080 "
```
![Terminal con systemctl status apache2 y la salida ss](./imgs/captura1.jpg)

![Navegador Apache](./imgs/captura2.jpg)

### 2. Elección del método: reverse proxy frente a AJP

Hay dos formas de conectar Apache con Tomcat:

| Método | Descripción | Observaciones |
| :--- | :--- | :--- |
| **Reverse proxy HTTP** (`mod_proxy_http`) | Apache reenvía las peticiones a Tomcat por HTTP (puerto `8080`). | No requiere cambios en `server.xml`. Es el método más sencillo y el recomendado actualmente. |
| **Conector AJP** (`mod_proxy_ajp`) | Apache se comunica con Tomcat por el protocolo binario AJP (puerto `8009`). | Viene desactivado por defecto por seguridad (vulnerabilidad *Ghostcat*) y, si se activa, requiere un secreto compartido. |

En esta práctica se utiliza el **reverse proxy HTTP**.

### 3. Configuración del reverse proxy

Se activan los módulos de proxy de Apache:

```bash
sudo a2enmod proxy proxy_http
```

Se crea un archivo de configuración específico:

```bash
sudo nano /etc/apache2/conf-available/tomcat-proxy.conf
```

Con el siguiente contenido:

```apache
ProxyPreserveHost On
ProxyPass        /hola http://localhost:8080/hola
ProxyPassReverse /hola http://localhost:8080/hola
```

- `ProxyPass` reenvía a Tomcat las peticiones que lleguen a Apache con la ruta `/hola`.
- `ProxyPassReverse` reescribe las cabeceras de redirección de Tomcat para que el cliente siga viendo la dirección de Apache.
- `ProxyPreserveHost On` mantiene el nombre de host original de la petición.

![Archivo tomcat-proxy.conf abierto](./imgs/captura3.jpg)

Se activa la configuración, se comprueba la sintaxis y se recarga Apache:

```bash
sudo a2enconf tomcat-proxy
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![Terminal mostando syntax ok](./imgs/captura4.jpg)

### 4. Verificación

Se comprueba que Tomcat sigue respondiendo directamente y que ahora también responde a través de Apache:

```bash
# Directo a Tomcat (puerto 8080)
curl -I http://localhost:8080/hola/

# A través de Apache (puerto 80)
curl -I http://localhost/hola/
```

En la segunda respuesta, la cabecera `Server: Apache/...` demuestra que la petición ha pasado por Apache.

![Terminal con los dos curl -I mostando ok](./imgs/captura5.jpg)

![Navegador con localhost sin el puerto](./imgs/captura6.jpg)

Para confirmar que la petición pasa por ambos servidores, se comparan sus registros de acceso:

```bash
sudo tail -n 3 /var/log/apache2/access.log
sudo tail -n 3 /var/log/tomcat10/localhost_access_log.$(date +%Y-%m-%d).txt
```

> 📸 **[CAPTURA 7 AQUÍ]:** Terminal con las líneas del registro de Apache y de Tomcat correspondientes a la petición `/hola/`.
![Terminal con las líneas de registro de apache y tomcat](./imgs/captura7.jpg)

### 5. Resumen del flujo

```
Cliente ──(puerto 80)──> Apache ──(proxy HTTP, puerto 8080)──> Tomcat ──> aplicación /hola
```

1. El navegador solicita `http://localhost/hola/` a Apache, en el puerto `80`.
2. Apache reconoce la ruta `/hola` según `ProxyPass` y reenvía la petición a `http://localhost:8080/hola`.
3. Coyote la recibe y Catalina la entrega a la aplicación.
4. La respuesta vuelve a Apache, que la devuelve al cliente.

### 6. Conclusiones

- Apache actúa como punto de entrada y Tomcat queda como servidor de aplicaciones en segundo plano.
- Este esquema permite que Apache sirva el contenido estático y Tomcat solo el dinámico, además de añadir HTTPS, balanceo de carga o control de acceso en una sola capa.
- Se ha usado reverse proxy HTTP en lugar de AJP por sencillez y seguridad.