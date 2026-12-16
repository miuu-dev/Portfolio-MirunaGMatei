<div align="center">

# EJERCICIOS TEMA 4

[![Author](https://img.shields.io/badge/Author-MirunaGMatei-purple?style=flat-square)](https://github.com/miuu-dev/Portfolio-MirunaGMatei)
[![Status](https://img.shields.io/badge/Status-Terminado-red?style=flat-square)](https://github.com/miuu-dev/Portfolio-MirunaGMatei)
![Obsidian/Docs](https://img.shields.io/badge/Docs-Markdown-purple?style=flat-square)

</div>

---

## 📋 ÍNDICE

1. [Apache Tomcat: Arquitectura e instalación](#-apache-tomcat-arquitectura-e-instalación)
2. [Tomcat: Archivos de configuración](#-tomcat-archivos-de-configuración)
3. [Tomcat: Despliegue de una aplicación web](#-tomcat-despliegue-de-una-aplicación-web)
4. [Integración Tomcat + Apache](#-integración-tomcat--apache)
5. [Tomcat: Configuración de seguridad](#-tomcat-configuración-de-seguridad)
6. [Tomcat: Manager y Host Manager](#-tomcat-manager-y-host-manager)
7. [Tomcat: Pruebas de funcionamiento y rendimiento](#-tomcat-pruebas-de-funcionamiento-y-rendimiento)
8. [Tomcat en contenedores Docker](#-tomcat-en-contenedores-docker)
9. [Documentación final](#-documentación-final)

---

## 💻 Apache Tomcat: Arquitectura e instalación

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He podido aprender qué es Apache Tomcat, para qué sirve y cómo instalarlo y configurarlo en una máquina virtual con Ubuntu Server. También he aprendido sobre su arquitectura y los componentes que lo forman, como Catalina, Coyote y Jasper, entendiendo qué función tiene cada uno dentro del servidor. Además, he podido instalar y poner en funcionamiento Tomcat, acceder a su página desde el navegador y realizar un primer despliegue de una aplicación JSP.

**2. ¿Qué no entiendes?**

Lo que más me cuesta entender es la diferencia entre algunos de los componentes internos de Tomcat, especialmente Catalina, Coyote y Jasper, ya que todos participan en el funcionamiento del servidor, pero realizan tareas diferentes. También me resulta algo complicado comprender la separación entre `CATALINA_HOME` y `CATALINA_BASE` y saber dónde se encuentra cada elemento en una instalación realizada mediante los repositorios de Ubuntu.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido poder instalar Tomcat y comprobar que realmente funciona, además de desplegar una pequeña aplicación JSP y verla desde el navegador. También me ha parecido interesante poder acceder a las herramientas Manager y Host Manager. Lo que menos me ha gustado ha sido la parte de configuración de usuarios y permisos, especialmente cuando aparecen errores de acceso como el 401 o el 403.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría profundizar más en la arquitectura interna de Tomcat y entender mejor cómo se procesa una petición desde que llega al servidor hasta que se devuelve una respuesta. También me gustaría aprender a desplegar aplicaciones Java más completas y comprender mejor cómo se relacionan los servidores web tradicionales con los servidores de aplicaciones.

**LINK:** [Tarea Realizada](./Tema4_Tarea1_MirunaGMatei/Ej1_MirunaGMatei.md)

---

## ⚙️ Tomcat: Archivos de configuración

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He aprendido dónde se encuentran los principales archivos de configuración de Apache Tomcat y para qué sirve cada uno de ellos. Especialmente `server.xml`, `tomcat-users.xml`, `context.xml` y `web.xml`. También he podido comprender que estos archivos no funcionan de manera independiente, sino que existe una relación entre ellos y que cada uno interviene en diferentes partes del funcionamiento del servidor. Me ha resultado interesante entender cómo se cargan los usuarios, cómo se configuran las aplicaciones y cómo se pueden establecer configuraciones generales o específicas para cada una.

**2. ¿Qué no entiendes?**

Lo que más me cuesta es comprender completamente las dependencias entre los diferentes archivos, especialmente saber cuál tiene prioridad cuando existen configuraciones globales y otras específicas dentro de una aplicación. También necesito familiarizarme más con la estructura XML de Tomcat y con los diferentes elementos que se pueden utilizar dentro de cada archivo.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido poder investigar la relación entre los archivos y representar cómo se comunican entre ellos. Me ha ayudado a entender que modificar un archivo puede afectar al funcionamiento de otras partes del servidor. Lo que menos me ha gustado ha sido la cantidad de configuraciones y rutas que hay que recordar, ya que al principio resulta bastante fácil confundirse.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría realizar más ejercicios prácticos modificando estos archivos y comprobando qué ocurre realmente cuando se cambia una configuración. Creo que sería interesante provocar algunos errores intencionadamente para aprender a identificarlos y solucionarlos, además de comprender mejor cómo personalizar Tomcat para diferentes aplicaciones.

**LINK:** [Tarea Realizada](./Tema4_Tarea2_MirunaGMatei/Ej2_MirunaGMatei.md)

---

## 📦 Tomcat: Despliegue de una aplicación web

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He aprendido cómo desplegar una aplicación web en Apache Tomcat utilizando un archivo WAR. También he podido entender cómo funciona el despliegue automático, cómo Tomcat detecta una nueva aplicación dentro de `webapps` y cómo crea su propio contexto para poder acceder a ella mediante una URL. Además, he aprendido qué ocurre internamente cuando se ejecuta una página JSP, especialmente cómo Jasper la transforma en un servlet Java para poder ejecutarla.

**2. ¿Qué no entiendes?**

Lo que más me cuesta comprender es todo el proceso interno que realiza Tomcat cuando recibe un archivo WAR, especialmente la parte relacionada con la creación del contexto, la carga de las clases y la compilación de los archivos JSP. Aunque he podido seguir los pasos y comprobar que funciona, todavía necesito practicar para entender mejor qué sucede detrás de cada comando.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido crear el archivo WAR y comprobar que Tomcat puede desplegarlo automáticamente sin tener que configurar manualmente cada parte de la aplicación. También me ha parecido muy interesante poder comprobar cómo Jasper genera el código Java correspondiente a una página JSP. Lo que menos me ha gustado ha sido la parte más teórica del proceso de despliegue, porque hay bastantes conceptos nuevos que pueden llegar a confundirse.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría aprender a desplegar aplicaciones web más completas, no solamente una página de prueba. También me gustaría conocer mejor las diferencias entre desplegar una aplicación manualmente, mediante un archivo WAR o utilizando las herramientas de administración de Tomcat.

**LINK:** [Tarea Realizada](./Tema4_Tarea3_MirunaGMatei/Ej3_MirunaGMatei.md)

---

## 🌐 Integración Tomcat + Apache

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He aprendido cómo integrar Apache HTTP Server con Apache Tomcat utilizando un proxy inverso. Antes de realizar esta práctica conocía ambos servidores por separado, pero no tenía demasiado claro cómo podían trabajar conjuntamente. Ahora entiendo que Apache puede actuar como punto de entrada para recibir las peticiones HTTP y reenviarlas a Tomcat, que es el encargado de ejecutar las aplicaciones Java. También he aprendido a configurar los módulos necesarios, utilizar `ProxyPass` y `ProxyPassReverse` y comprobar el funcionamiento mediante comandos como `curl`.

**2. ¿Qué no entiendes?**

Lo que más me cuesta comprender es la configuración del proxy inverso y la función exacta de cada una de sus directivas. Especialmente la diferencia entre `ProxyPass` y `ProxyPassReverse`, ya que ambas intervienen en la comunicación entre Apache y Tomcat, pero realizan funciones distintas. También necesito entender mejor cómo se gestionan las cabeceras HTTP durante este proceso.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido comprobar que podía acceder a la aplicación de Tomcat utilizando simplemente `http://localhost`, sin necesidad de escribir el puerto 8080. Me ha parecido bastante interesante ver cómo dos servidores diferentes pueden trabajar conjuntamente y cómo una petición pasa de uno a otro. Lo que menos me ha gustado ha sido la configuración inicial, porque hay que prestar bastante atención a las rutas, los puertos y los módulos habilitados.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría aprender a integrar Tomcat con Apache utilizando HTTPS y certificados SSL/TLS, además de conocer otras posibilidades del proxy inverso. También me gustaría probar configuraciones con varias aplicaciones o incluso varios servidores Tomcat para entender cómo se podría distribuir el tráfico entre ellos.

**LINK:** [Tarea Realizada](./Tema4_Tarea4_MirunaGMatei/Ej4_MirunaGMatei.md)

---

## 🔐 Tomcat: Configuración de seguridad

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He aprendido a configurar diferentes mecanismos de seguridad dentro de Apache Tomcat. Entre ellos, la creación de usuarios y roles mediante `tomcat-users.xml`, la restricción del acceso a determinadas aplicaciones y la utilización de `RemoteAddrValve` para controlar desde qué direcciones IP se puede acceder. También he podido aprender a configurar HTTPS mediante un certificado y un keystore, comprendiendo la importancia de cifrar las comunicaciones para proteger las credenciales y la información que se transmite entre el cliente y el servidor.

**2. ¿Qué no entiendes?**

Lo que más me cuesta entender es la diferencia entre autenticación y autorización, ya que ambas están relacionadas con la seguridad, pero no significan lo mismo. También me resulta algo complicado comprender cómo funcionan los certificados, los keystores y las diferentes configuraciones SSL dentro de Tomcat. Por último, la parte del Security Manager me ha parecido bastante compleja debido a su relación con los permisos de Java y su estado de obsolescencia en las versiones actuales.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido poder configurar el acceso al Manager mediante usuarios y contraseñas y comprobar cómo cambia la respuesta dependiendo de si las credenciales son correctas o no. También me ha parecido interesante configurar HTTPS y ver cómo el navegador utiliza una conexión cifrada. Lo que menos me ha gustado ha sido la cantidad de configuraciones necesarias para conseguir que todo funcione correctamente, especialmente cuando aparecen errores relacionados con los certificados o los permisos.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría profundizar en la seguridad de los servidores web y aprender a configurar certificados emitidos por una autoridad certificadora reconocida. También me gustaría conocer más mecanismos para proteger las aplicaciones, controlar los accesos y evitar que usuarios no autorizados puedan acceder a información o herramientas de administración.

**LINK:** [Tarea Realizada](./Tema4_Tarea5_MirunaGMatei/Ej5_MirunaGMatei.md)

---

## 🖱 Tomcat: Manager y Host Manager

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He aprendido para qué sirven las herramientas Manager y Host Manager de Apache Tomcat y cuáles son sus principales diferencias. Manager permite administrar las aplicaciones desplegadas en el servidor, pudiendo iniciarlas, detenerlas, recargarlas o eliminarlas. Por otro lado, Host Manager permite administrar los hosts virtuales y crear diferentes entornos para alojar aplicaciones. También he aprendido a configurar los permisos necesarios para acceder a estas herramientas y a crear un host virtual personalizado utilizando un dominio local como `miweb.local`.

**2. ¿Qué no entiendes?**

Lo que más me cuesta comprender es la diferencia entre un contexto y un host virtual, ya que ambos están relacionados con la organización de las aplicaciones dentro de Tomcat. También necesito practicar más la configuración de los hosts virtuales y entender mejor cómo se relacionan los nombres de dominio con los directorios donde se encuentran las aplicaciones.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido poder crear mi propio host virtual y acceder a él utilizando `miweb.local`. Me ha parecido bastante interesante comprobar que Tomcat permite administrar diferentes hosts y aplicaciones desde una interfaz gráfica sin tener que realizar todos los cambios directamente desde la terminal. Lo que menos me ha gustado ha sido la configuración de los permisos y las restricciones de acceso, porque hay que tener cuidado con los roles y las direcciones IP permitidas.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría aprender a administrar varios hosts virtuales con diferentes aplicaciones y dominios, así como conocer mejor cómo se utilizarían estas herramientas en un entorno real. También me gustaría profundizar en la administración de aplicaciones mediante archivos WAR y conocer otras formas de automatizar estos procesos.

**LINK:** [Tarea Realizada](./Tema4_Tarea6_MirunaGMatei/Ej6_MirunaGMatei.md)

---

## 📊 Tomcat: Pruebas de funcionamiento y rendimiento

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He aprendido cómo realizar pruebas de funcionamiento y rendimiento en Apache Tomcat utilizando herramientas como ApacheBench (`ab`). También he podido conocer diferentes parámetros que influyen en el rendimiento del servidor, como `maxThreads` y `acceptCount`, y cómo pueden afectar a la capacidad de Tomcat para atender varias peticiones simultáneamente. Además, he aprendido a interpretar métricas como las peticiones por segundo, el tiempo medio de respuesta y los percentiles 95 y 99.

**2. ¿Qué no entiendes?**

Lo que más me cuesta entender es cómo interpretar correctamente todos los resultados que se obtienen durante las pruebas de rendimiento y saber cuándo un resultado es realmente bueno o malo. También necesito comprender mejor cómo influyen los recursos de la máquina virtual, como la CPU y la memoria RAM, en los resultados, y cómo distinguir si el problema está en Tomcat o en los propios recursos disponibles.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido poder realizar pruebas de carga y comprobar cómo se comporta el servidor cuando recibe muchas peticiones al mismo tiempo. Me ha parecido interesante poder modificar algunos parámetros de configuración y ver cómo pueden cambiar los resultados. Lo que menos me ha gustado ha sido la interpretación de las métricas, ya que hay bastantes valores diferentes y todavía necesito practicar para saber qué conclusiones sacar de ellos.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría realizar más pruebas de rendimiento con diferentes configuraciones y comparar los resultados para entender mejor cómo optimizar un servidor. También me gustaría probar estas pruebas con aplicaciones más completas y estudiar cómo se comporta Tomcat cuando hay muchos usuarios conectados simultáneamente.

**LINK:** [Tarea Realizada](./Tema4_Tarea7_MirunaGMatei/Ej7_MirunaGMatei.md)

---

## 🐳 Tomcat en contenedores Docker

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He aprendido cómo ejecutar Apache Tomcat utilizando Docker y cómo trabajar con imágenes y contenedores. También he podido descargar la imagen oficial de Tomcat, crear y ejecutar contenedores, publicar puertos para acceder al servidor desde el navegador y utilizar volúmenes para compartir archivos entre el sistema anfitrión y el contenedor. Además, he aprendido a crear una imagen personalizada mediante un `Dockerfile` y a comprender las diferencias entre tener Tomcat instalado directamente en Ubuntu y ejecutarlo dentro de un contenedor.

**2. ¿Qué no entiendes?**

Lo que más me cuesta comprender es la diferencia entre una imagen y un contenedor, ya que al principio pueden parecer prácticamente lo mismo. También necesito practicar más el funcionamiento de los volúmenes, las redes y la persistencia de los datos, especialmente para entender qué ocurre cuando se elimina un contenedor y cómo se pueden conservar los archivos y las configuraciones.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido poder ejecutar Tomcat utilizando Docker sin necesidad de realizar toda la instalación manualmente en Ubuntu. También me ha parecido muy interesante crear mi propia imagen mediante un `Dockerfile` y comprobar que puedo ejecutar la aplicación en un puerto diferente. Lo que menos me ha gustado ha sido tener que familiarizarme con algunos comandos nuevos de Docker y entender cómo se relacionan los puertos del contenedor con los del sistema anfitrión.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría profundizar más en Docker y aprender a utilizar Docker Compose para administrar varios servicios al mismo tiempo, por ejemplo, Tomcat junto con una base de datos. También me gustaría aprender a crear entornos de desarrollo más completos y conocer cómo se utilizan los contenedores en proyectos reales y en servidores de producción.

**LINK:** [Tarea Realizada](./Tema4_Tarea8_MirunaGMatei/Ej8_MirunaGMatei.md)

---

## 📚 Documentación final

**CUESTIONARIO**

**1. ¿Qué has aprendido?**

He podido recopilar y organizar todos los conocimientos adquiridos durante el tema, comprendiendo mejor cómo funciona Apache Tomcat desde su instalación hasta su administración y despliegue de aplicaciones. He repasado su arquitectura, sus componentes principales, los archivos de configuración, la integración con Apache HTTP Server, los mecanismos de seguridad y las pruebas de rendimiento. Además, he podido relacionar todo esto con Docker y entender las diferentes posibilidades que existen para desplegar y administrar un servidor Tomcat.

**2. ¿Qué no entiendes?**

Aunque ahora tengo una visión más general de cómo funciona Tomcat, todavía hay algunos apartados que necesito practicar más, especialmente la configuración avanzada de seguridad, la optimización del rendimiento y la administración de los diferentes componentes del servidor. También me gustaría comprender mejor cómo se aplican todas estas configuraciones en entornos profesionales.

**3. ¿Qué es lo que más te ha gustado? ¿Y lo que no?**

Lo que más me ha gustado ha sido poder unir todos los ejercicios y comprobar que los diferentes apartados están relacionados entre sí. Me ha resultado interesante pasar de una instalación básica de Tomcat a tener una aplicación desplegada, protegida, accesible mediante Apache y ejecutándose también en Docker. Lo que menos me ha gustado ha sido la cantidad de conceptos nuevos que hay que asimilar, especialmente los relacionados con la configuración interna y la seguridad.

**4. ¿Qué más te gustaría hacer sobre el temario?**

Me gustaría seguir trabajando con Apache Tomcat y utilizarlo en proyectos más completos, integrándolo con aplicaciones Java y bases de datos. También me gustaría aprender a desplegar aplicaciones en un entorno más parecido al de producción, utilizando HTTPS, Docker Compose y configuraciones de seguridad más avanzadas. Creo que sería una buena forma de afianzar todos los conocimientos adquiridos durante este tema.

**LINK:** [Documentación Final](./Tema4_Tarea9_DocumentacionFinal_MirunaGMatei/DocumentacionFinal_MirunaGMatei.md)

---

