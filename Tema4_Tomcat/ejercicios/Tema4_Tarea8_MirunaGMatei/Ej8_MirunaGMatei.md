# Tomcat en contenedores (Docker)

| | |
| :--- | :--- |
| **Autora** | Miruna Georgiana Matei (Miuu) |
| **Sistema operativo** | Ubuntu 24.04 LTS |
| **Servicio** | Apache Tomcat en Docker (imagen oficial `tomcat`) |

---

## 1. Descarga de la imagen oficial

Se comprueba que Docker está instalado y se descarga la imagen:

```bash
docker --version
docker pull tomcat:latest
docker images tomcat
```

Si Docker no está instalado: `sudo apt install docker.io -y`. Para usar `docker` sin `sudo`, se añade el usuario al grupo `docker` y se reabre la sesión:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

![Terminal con docker pull completado](./imgs/captura1.jpg)

![Salida de docker images tomcat](./imgs/captura2.jpg)

## 2. Montaje de una aplicación en `/usr/local/tomcat/webapps`

Se prepara una carpeta en la máquina anfitriona con la aplicación `hola.war` de las prácticas anteriores y se monta como volumen (*bind mount*) en el directorio `webapps` del contenedor:

```bash
mkdir -p ~/docker-tomcat/webapps
cp ~/hola.war ~/docker-tomcat/webapps/

docker run -d \
  --name tomcat-docker \
  -p 8081:8080 \
  -v ~/docker-tomcat/webapps:/usr/local/tomcat/webapps \
  tomcat:latest
```

| Opción | Significado |
| :--- | :--- |
| `-d` | Ejecuta el contenedor en segundo plano. |
| `--name tomcat-docker` | Nombre del contenedor. |
| `-p 8081:8080` | Publica el puerto 8080 del contenedor en el 8081 del anfitrión (el 8080 lo usa el Tomcat nativo). |
| `-v ruta:/usr/local/tomcat/webapps` | Monta la carpeta del anfitrión en el directorio de aplicaciones del contenedor. |

Tomcat tarda unos segundos en arrancar, por lo que se espera antes de consultar el estado y el registro:

```bash
sleep 10
docker ps
docker logs tomcat-docker | grep -i -E "Deploying|Deployment|Server startup"
```

En el registro aparece el despliegue automático de `hola.war`, igual que en el Tomcat nativo.

![Terminal con docker run y docker ps](./imgs/captura3.jpg)

![Registro del contenedor con el despliegue de hola.war](./imgs/captura4.jpg)

## 3. Verificación

```bash
curl -I http://localhost:8081/hola/
```

Y desde el navegador: `http://localhost:8081/hola/`.

Se comprueba que la aplicación se ha desempaquetado dentro del contenedor y también en la carpeta compartida del anfitrión:

```bash
docker exec tomcat-docker ls /usr/local/tomcat/webapps
ls -l ~/docker-tomcat/webapps
```

La carpeta `hola/` aparece en el anfitrión con propietario `root`, porque el contenedor ejecuta Tomcat como `root` por defecto.

Se consultan las versiones incluidas en la imagen y la estructura de directorios del contenedor:

```bash
docker exec tomcat-docker catalina.sh version
docker exec tomcat-docker java -version
docker exec tomcat-docker ls /usr/local/tomcat
```

![Navegador con la aplicación hola en el puerto 8081](./imgs/captura5.jpg)

![Contenido de webapps en el contenedor y en el anfitrión](./imgs/captura6.jpg)

![Versión de Tomcat, versión de Java y estructura de directorios](./imgs/captura7.jpg)

## 4. Variante: imagen propia con Dockerfile

Para que la aplicación forme parte de la imagen, en lugar de montarla desde fuera, se crea un `Dockerfile` en una carpeta nueva junto con el WAR:

```bash
mkdir -p ~/tomcat-hola && cd ~/tomcat-hola
cp ~/hola.war .

cat > Dockerfile <<'EOF'
FROM tomcat:latest
COPY hola.war /usr/local/tomcat/webapps/
EXPOSE 8080
EOF

cat Dockerfile
```

Se construye la imagen, se ejecuta el contenedor y se comprueba el acceso:

```bash
docker build -t tomcat-hola .
docker run -d --name tomcat-hola -p 8082:8080 tomcat-hola
sleep 10
curl -I http://localhost:8082/hola/
```

![Construcción de la imagen y acceso a la aplicación en el puerto 8082](./imgs/captura8.jpg)

## 5. Diferencias entre Tomcat nativo y Tomcat en contenedor

| Aspecto | Tomcat nativo (Ubuntu, `apt`) | Tomcat en contenedor (Docker) |
| :--- | :--- | :--- |
| **Instalación** | Paquete `tomcat10` con sus dependencias (Java). | Imagen que ya incluye Tomcat y Java (`docker pull`). |
| **Versión** | La que ofrece el repositorio de la distribución. | La que indique la etiqueta de la imagen (`latest`, `10.1`, `11`...), y se pueden tener varias a la vez. |
| **Estructura de directorios** | Repartida por el sistema (`/etc/tomcat10`, `/var/lib/tomcat10`, `/var/log/tomcat10`). | Todo en `/usr/local/tomcat` (`CATALINA_HOME`), como una instalación manual. |
| **Gestión del servicio** | `systemctl start/stop/restart tomcat10`. | `docker start/stop/restart`, con política `--restart` para el arranque automático. |
| **Configuración** | Edición de ficheros en `/etc/tomcat10`. | Variables de entorno (`JAVA_OPTS`, `CATALINA_OPTS`), volúmenes con la configuración o una imagen personalizada. |
| **Aplicaciones** | Se copian a `/var/lib/tomcat10/webapps`. | Volumen montado en `/usr/local/tomcat/webapps` o copiadas a la imagen con `COPY`. |
| **Registros** | Ficheros en `/var/log/tomcat10`. | Salida estándar, consultable con `docker logs`. |
| **Red y puertos** | Escucha directamente en los puertos del sistema. | Puertos internos que se publican con `-p`; red virtual propia de Docker. |
| **Aislamiento** | Comparte el sistema de archivos y los procesos del anfitrión. | Aislado mediante *namespaces* y *cgroups*; límites de recursos con `--memory` y `--cpus`. |
| **Persistencia** | Los datos están en el sistema de archivos del anfitrión. | El sistema de archivos del contenedor es efímero; los datos deben estar en volúmenes. |
| **Portabilidad y reproducibilidad** | Depende de la configuración de cada máquina. | La misma imagen funciona igual en cualquier equipo con Docker. |
| **Actualización** | `apt upgrade`. | Descargar la nueva imagen y recrear el contenedor. |
| **Usuario de ejecución** | Usuario dedicado `tomcat`, sin privilegios. | La imagen oficial ejecuta Tomcat como `root` por defecto, y conviene configurar un usuario sin privilegios en producción. |
| **Despliegue y escalado** | Instalación manual en cada servidor. | Se despliega en cualquier plataforma de contenedores y se escala con orquestadores (Docker Compose, Kubernetes). |
| **Rendimiento** | Acceso directo al hardware. | Sobrecarga muy pequeña de CPU, algo más de latencia de red por la capa de NAT. |

**Resumen:** el Tomcat nativo se integra con el sistema (servicio, rutas y usuarios de la distribución), mientras que el Tomcat en contenedor es un entorno autocontenido, portable y desechable, a cambio de gestionar los volúmenes, los puertos y los registros con las herramientas de Docker.

## 6. Limpieza

```bash
docker stop tomcat-docker tomcat-hola
docker rm tomcat-docker tomcat-hola
```

## 7. Conclusiones

- Docker permite tener Tomcat funcionando con un solo comando, sin instalar Java ni configurar el sistema.
- Montar `webapps` como volumen hace que desplegar sea tan simple como copiar un WAR en una carpeta, igual que en el Tomcat nativo.
- Un contenedor es efímero y reproducible, por lo que su configuración y sus datos deben estar en volúmenes o en la imagen.
- La misma imagen se puede ejecutar sin cambios en un servidor en la nube.