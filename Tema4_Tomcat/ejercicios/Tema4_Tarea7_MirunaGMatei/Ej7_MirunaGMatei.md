
# Tomcat: Pruebas de funcionamiento y rendimiento
 
**Autora:** Miruna Georgiana Matei (Miuu)  
**Sistema Operativo:** Ubuntu 24.04 LTS  
**Servicio:** Apache Tomcat 10.1 (paquete `tomcat10`)  
 
---

## Pruebas de funcionamiento y rendimiento en Tomcat

### 1. Preparación

**Herramientas utilizadas:**

| Herramienta | Uso |
| :--- | :--- |
| `curl` | Pruebas funcionales y peticiones en paralelo (`--parallel`). |
| ApacheBench (`ab`) | Pruebas de carga con número de peticiones y concurrencia configurables. |

```bash
# ApacheBench viene en el paquete apache2-utils
sudo apt install apache2-utils -y
ab -V

# Carpeta de resultados y copia de seguridad de la configuración original
mkdir -p ~/pruebas
sudo cp /etc/tomcat10/server.xml ~/pruebas/server.xml.original
```

![Terminal con la instalación de apache2-utils y la salida de ab -V](./imgs/captura1.jpg)

**Entorno de pruebas:** se anotan los recursos de la máquina virtual, porque condicionan los resultados.

```bash
nproc
free -h
java -version
```

![Terminal con `nproc`, `free -h` y la versión de Java](./imgs/captura2.jpg)

---

### 2. Pruebas de funcionamiento

Se comprueba que la aplicación responde correctamente antes de medir su rendimiento:

```bash
# Código de estado y tiempos de una petición
curl -s -o /dev/null -w "Código: %{http_code}  Conexión: %{time_connect}s  Total: %{time_total}s\n" http://localhost:8080/hola/

# Contenido y cabeceras
curl -i http://localhost:8080/hola/

# 200 peticiones, hasta 50 a la vez (curl --parallel)
curl --parallel --parallel-max 50 -s -o /dev/null \
  -w "%{http_code} %{time_total}\n" "http://localhost:8080/hola/?n=[1-200]" | sort | uniq -c | sort -rn | head
```

El último comando agrupa los resultados: si las 200 peticiones devuelven `200`, el servidor responde correctamente en paralelo.

![Terminal con el `curl` de tiempos y el resultado de las peticiones en paralelo.](./imgs/captura3.jpg)

---

### 3. Metodología de la prueba de carga

Para que la comparación sea justa, en cada configuración se sigue el mismo procedimiento:

1. Se edita `server.xml` y se reinicia Tomcat.
2. Se hace una **petición de calentamiento**, porque la primera vez Jasper compila el JSP y distorsiona la medida.
3. Se ejecutan las mismas dos pruebas de carga y se guardan los resultados.

```bash
# Aumenta el límite de ficheros abiertos para esta sesión (evita errores de ab con alta concurrencia)
ulimit -n 4096

# Calentamiento
ab -n 200 -c 10 http://localhost:8080/hola/ > /dev/null

# Prueba 1: 10000 peticiones, 100 concurrentes
ab -n 10000 -c 100 -r http://localhost:8080/hola/ | tee ~/pruebas/NOMBRE_c100.txt

# Prueba 2: 10000 peticiones, 500 concurrentes
ab -n 10000 -c 500 -r http://localhost:8080/hola/ | tee ~/pruebas/NOMBRE_c500.txt
```

`NOMBRE` será `A_defecto`, `B_limitada` o `C_ajustada` según la configuración. La opción `-r` hace que `ab` no se detenga ante errores de conexión.

Durante la prueba, en otra terminal, se puede observar la carga y el número de hilos de Tomcat:

```bash
top -b -n 1 | head -15
ps -o nlwp= -p $(systemctl show tomcat10 -p MainPID --value)
```

![`top` durante la prueba, con el proceso `java` consumiendo CPU.](./imgs/captura4.jpg)

---

### 4. Configuración A: valores por defecto (antes)

Se comprueba el conector actual (puerto 8080):

```bash
sudo grep -n -A4 'port="8080"' /etc/tomcat10/server.xml
```

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />
```

Con esta configuración, Tomcat usa sus valores por defecto: `maxThreads=200`, `minSpareThreads=10`, `acceptCount=100`, `maxConnections=8192`.

```bash
sudo systemctl restart tomcat10
sleep 5
# Se ejecutan el calentamiento y las dos pruebas con NOMBRE = A_defecto
```

![Conector por defecto en `server.xml`](./imgs/captura5.jpg)

![prueba 1](./imgs/captura6.jpg)

![prueba 2](./imgs/captura7.jpg)

---

### 5. Configuración B: limitada (cuello de botella)

Se reducen los hilos y la cola de espera para observar el efecto de un mal dimensionado:

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           maxThreads="10"
           minSpareThreads="5"
           acceptCount="5"
           redirectPort="8443" />
```

```bash
sudo nano /etc/tomcat10/server.xml
sudo systemctl restart tomcat10
sleep 5
# Se ejecutan el calentamiento y las dos pruebas con NOMBRE = B_limitada
```

Con pocos hilos y una cola muy corta, las peticiones que no caben se rechazan o se retrasan, de modo que aumentan las peticiones fallidas y el tiempo de respuesta.

> 📸 **[CAPTURA 8 AQUÍ]:** Conector limitado en `server.xml`.
![Conector limitado en `server.xml](./imgs/captura8.jpg)

> 📸 **[CAPTURA 9 AQUÍ]:** Salida de `ab` (c=500) de la configuración B, con `Failed requests` o tiempos peores.
![](./imgs/)

---

### 6. Configuración C: ajustada (después)

Se aumentan los hilos y la cola, y se afinan los tiempos de espera:

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="10000"
           keepAliveTimeout="15000"
           maxKeepAliveRequests="200"
           maxThreads="300"
           minSpareThreads="50"
           maxConnections="8192"
           acceptCount="200"
           redirectPort="8443" />
```

| Parámetro | Defecto | Ajustado | Qué controla |
| :--- | :--- | :--- | :--- |
| `maxThreads` | 200 | 300 | Máximo de hilos que procesan peticiones a la vez. |
| `minSpareThreads` | 10 | 50 | Hilos que se mantienen listos, para absorber picos sin crear hilos al momento. |
| `acceptCount` | 100 | 200 | Longitud de la cola de conexiones cuando todos los hilos están ocupados. |
| `maxConnections` | 8192 | 8192 | Máximo de conexiones que Tomcat acepta a la vez. |
| `connectionTimeout` | 20000 ms | 10000 ms | Tiempo máximo de espera de la petición tras conectar; libera antes las conexiones inactivas. |
| `keepAliveTimeout` | = `connectionTimeout` | 15000 ms | Tiempo que se mantiene abierta una conexión persistente. |
| `maxKeepAliveRequests` | 100 | 200 | Peticiones que se atienden por conexión persistente. |

```bash
sudo nano /etc/tomcat10/server.xml
sudo systemctl restart tomcat10
sleep 5
# Se ejecutan el calentamiento y las dos pruebas con NOMBRE = C_ajustada
```

![Conector ajustado en `server.xml`](./imgs/captura10.jpg)

![Salida de `ab` (c=100) de la configuración C](./imgs/captura11.jpg)

![Salida de `ab` (c=500) de la configuración C](./imgs/captura12.jpg)

---

### 7. Registro y comparación de resultados

Para extraer las métricas de todos los ficheros a la vez:

```bash
for f in ~/pruebas/*_c*.txt; do
  echo "=== $(basename $f)"
  grep -E "Complete requests|Failed requests|Non-2xx|Requests per second|Time per request|  95%|  99%" "$f"
done
```

![Terminal con el resumen de métricas de todos los ficheros](./imgs/captura13.jpg)

Se rellena la tabla con los valores obtenidos (ejemplo de formato; sustituir por los datos reales):

| Métrica | A (defecto) c=100 | B (limitada) c=100 | C (ajustada) c=100 | A c=500 | B c=500 | C c=500 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Peticiones por segundo | | | | | | |
| Tiempo medio por petición (ms) | | | | | | |
| Percentil 95 (ms) | | | | | | |
| Percentil 99 (ms) | | | | | | |
| Peticiones fallidas | | | | | | |

**Cómo interpretar las métricas:**

- **Requests per second:** cuanto más alto, mejor.
- **Time per request (mean):** tiempo medio que espera cada cliente; cuanto más bajo, mejor.
- **95% / 99%:** el 95 % (o 99 %) de las peticiones se atendió en ese tiempo o menos; reflejan los casos más lentos.
- **Failed requests / Non-2xx:** peticiones que fallaron o devolvieron un error.

---

### 8. Análisis y conclusiones

*(Se completa con los datos reales. Estructura sugerida:)*

- **Configuración B:** al limitar los hilos y la cola, el rendimiento (empeoró / se saturó) con 500 clientes concurrentes, con X peticiones fallidas.
- **Configuración C frente a A:** el cambio de rendimiento fue (mejora / diferencia pequeña) de X % en peticiones por segundo y X ms en el tiempo medio.
- **Valor de los ajustes:** `maxThreads` y `acceptCount` importan sobre todo cuando la concurrencia supera los valores por defecto; con una aplicación muy ligera, el límite real suele ser la CPU de la máquina virtual.
- **Limitaciones de la prueba:** `ab` y Tomcat comparten la CPU de la misma VM, y los resultados varían entre ejecuciones, por lo que se repitió cada prueba y se tomó el valor representativo.
- **Recomendación:** dimensionar los hilos según la carga esperada y los recursos disponibles, y volver a medir tras cada cambio.

---

### 9. Restauración de la configuración original

```bash
sudo cp ~/pruebas/server.xml.original /etc/tomcat10/server.xml
sudo systemctl restart tomcat10
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/hola/
```

### 10. (Opcional) Prueba a través de Apache

Si se mantiene el reverse proxy de la práctica anterior, se puede medir el coste de pasar por Apache:

```bash
ab -n 10000 -c 100 -r http://localhost/hola/ | tee ~/pruebas/A_proxy_apache_c100.txt
```

![Prueba a través de Apache](./imgs/captura14.jpg)