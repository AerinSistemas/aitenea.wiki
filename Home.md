# AITENEA
## 1. Instalación de Altenea
### 1.1 Introducción
####  
AItenea es un framework de machine learning de propósito general cuya principal virtud se encuentra en su capacidad para convertir cualquier algoritmo implementado en un elemento disponible en una capa de visualización para una programación visual mediante flujos. Con esta filosofía resulta mucho más directo pasar de una implementación teórica o de prueba de concepto a un bloque de funcionalidad preparado para la producción. Desde un punto de vista formal AItenea unifica las fases de preparación y transformación de datos, modelado, evaluación y despliegue, incorporando al mismo tiempo un mecanismo para añadir en esta cadena algoritmos nuevos desde su formulación matemática. De forma más descriptiva el objetivo de AItenea es poder disponer de un sistema capaz de poner en producción y/o ensayar modelos de machine learning sin necesidad de hacer codificación alguna, todo ello de forma muy intuitiva. Además el diseño de AItenea facilita la incorporación rápida de nuevos algoritmos por lo que no deberían existir límites evidentes al crecimiento y ampliación de métodos, por novedosos que estos resulten. Para alcanzar estos objetivos AItenea se compone de tres capas o niveles. A modo de introducción diremos que estos tres niveles son:
Capa de bajo nivel o núcleo de la aplicación. Está conformada por una serie de clases y metaclases que permiten transformar los datos y realizar los modelos de machine learning.
Una capa intermedia, a modo de interfaz, entre la capa de bajo nivel y la capa superior.
Una capa de alto nivel amigable a modo de interfaz gráfica de usuario para poder usar la funcionalidad de la capa de bajo nivel mediante programación de flujos.

### 1.2 Dependencias
####
Antes de desplegar el proyecto es necesario disponer de las siguientes dependencias:

* Disponer de la herramienta de control de versiones, Git ([https://git-scm.com/doc](https://git-scm.com/doc)).
**sudo apt install git-all **

* Incluir el repositorio _ElasticTools_ dentro de la carpeta raíz de AItenea a través del siguiente comando: 
	
**git clone https://github.com/AerinSistemas/ElasticTools.git**

* Instalar make en nuestro equipo con el siguiente comando:
            
**sudo apt-get install build-essential**

Instalar **bash**       

**sudo apt install bash-completion**

* Se requiere instalar Docker (si se quiere hacer un despliegue para desarrollo), y se recomienda seguir las instrucciones del desarrollador:

[https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

[https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

* Se debe comprobar si dentro del directorio raíz aitenea existe la carpeta data/csv. En caso de que la carpeta no existiese se deben seguir los siguientes pasos:
-entrar dentro del directorio Docker/backend
-abrir fichero Dockerfile e incluir las siguientes líneas: 
      
**RUN mkdir /opt/aitenea/data **  
      
**RUN mkdir /opt/aitenea/data/csv/**

### 1.3. Despliegue
#### 
Actualmente AItenea cuenta con tres opciones de despliegue:

* **Desarrollo:** Despliegue usando Docker y recarga de nodos automática al modificar su código.

* **Producción:** Despliegue sin Docker.

* **Producción en varios equipos:** Despliegue sin Docker, separando Node-RED y Django/Redis  en 2 equipos diferentes.

El código desarrollado para este proyecto está disponible en el repositorio Git:
[https://github.com/AerinSistemas/Aitenea](https://github.com/AerinSistemas/Aitenea).

Para clonar el repositorio:

**git clone https://github.com/AerinSistemas/Aitenea.git**

##### 1.3.1 Despliegue para desarrollo (con Docker)

Si deseamos desplegar la opción de desarrollo se deben seguir los siguientes pasos:
* Generar el entorno. Nos situamos dentro del directorio raíz de AItenea y ejecutamos:
           
   **make devel** 

* Iniciar el entorno. Una vez ejecutado el paso anterior, usamos el siguiente comando:

  **make run** 

Para un despliegue correcto, desde cero, previamente se deben borrar todos los contenedores, volúmenes e imágenes relacionados con AItenea. 

##### 1.3.2. Despliegue para producción (sin Docker)

Si deseamos desplegar la opción de producción se deben seguir los siguientes pasos:

* Generar entorno de producción. Situados dentro de la carpeta raíz de AItenea ejecutamos:

**make production**

Al ejecutar el _script_ de despliegue, este nos preguntará por nuestro valores personalizados, si no queremos modificarlo, al pulsar _Enter_ se asignan los valores por defecto ([Figura 1.1 Despliegue de producción](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=id.n98y4mj73ou1)):
- Django: 7000.
- Redis: 6379.
- Node-RED: 1880.



IMAGEN 1




* Iniciar Django y Redis. Situados en el directorio raíz ejecutamos:

**make run-production-backend**

* Iniciar el entorno Node-RED. Situados en el directorio raíz AItenea ejecutamos:

**make run-production-nodered**

##### 1.3.3. Despliegue para producción en varios equipos

AItenea cuenta con una opción de despliegue en la cual la parte de Django/Redis y la parte de Node-Red se puedan desplegar en equipos diferentes [Figura 1.2. Representación esquemática de despliegue en varios equipos](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.dcuihyw0cunt).

El script pedirá introducir la IP pública del equipo donde estará desplegada la otra parte de AItenea: 

* Al desplegar el entorno de Node-RED deberemos introducir la IP de Django/Redis.

* Al desplegar el entorno de Django/Redis debemos introducir la IP de Node-RED.

Cuando el script lo pida, deberemos definir los puertos externos que queramos usar, si no introducimos puertos se asignan los valores por defecto:

-Django: 7000.

-Redis: 6379.

-Node-RED: 1880.



IMAGEN 2



Figura 1.2. Representación esquemática de despliegue en varios equipos

Despliegue en el primer equipo:

* Generamos el entorno para Django/Redis con el siguiente comando:

**make production-backend**

Nos pedirá introducir IP y puertos del equipo.

* Iniciamos Django y Redis, a través del comando:

**make run-production-backend **

Despliegue en el segundo equipo:

* Generamos el entorno para Node-RED con el siguiente comando:

**make production-nodered**

Nos pedirá introducir IP y puertos del equipo.

* Iniciamos Node-RED, a través del comando:

**make run-production-nodered **

### 1.4 Estructura del repositorio AItenea
####

Una vez que el usuario haya instalado AItenea siguiendo las indicaciones [1.3. Despliegue](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#heading=h.gyzh312kb0cm) se encuentra una estructura de directorios como la que describimos a continuación:

aitenea/

        _|---- aitenea_api_

        _|---- aitenea_core_

        _|---- aitenea_node-red_

        _|---- docker_

        _|---- docs_

        _|---- elastictools_

        _|---- exceptions_

        _|---- logsconf_

        _|---- scripts_

        ___init__.py_

        _.env_

        _.gitingnore_

        _.gitlab-ci.yml_

        _babe.config.json_

        _docker-compose.yml_

        _makefile_

        _package.json_

        _Readme.md_

        _redis.conf_

        _webpack.config.js_


**aitenea_api:** representa la capa de negocio. Esta capa proporciona una API REST totalmente funcional que sirve como interfaz entre una aplicación de alto nivel y el núcleo o aitenea_core.  

**aitenea_core:** incluye los elementos básicos que conforman la capa de bajo nivel y los métodos o algoritmos introducidos, ya sean de transformación o de machine learning. 

**aitenea_node-red:** Contiene la arquitectura de los nodos implementados específicamente para AItenea; los correspondiente ficheros .html, .js, package.json.

**elastictools:** Es la herramienta desarrollada a medida para conectar una base de datos Elasticsearch con AItenea. Su funcionalidad es gestionar los índices existentes en la base de datos.

**docs:** contiene los manuales explicativos de aitene_core, aitene_api, y aitene_nodes.

**exceptions:** Incluye las clases auxiliares de AItenea para gestionar las excepciones.

**logsconf:** Incluye las herramientas del logging de AItenea.

**scripts: **Contiene todo los scripts de instalación de AItenea.
En los siguiente capítulos describiremos con un poco más de detalle la estructura de la capa de bajo nivel aitenea_core, y la capa de alto nivel aitenea_node-red.


## 2. AItenea en 30 minutos
####
Existen dos formas de usar AItenea: una AItenea para un uso amigable, que no requiere conocimientos de programación previos, AItenea Node-Desk; por otro lado un uso de AItenea como framework, cuyo fin es el de codificar nuevos algoritmos para que estos puedan usarse posteriormente en el AItenea Node-Desk. En este paseo por AItenea nos centraremos exclusivamente en  AItenea Node-Desk, dejando su uso como framework para el capítulo “Guía de desarrollo”. 


### 2.1. Un paseo por AItenea Node-Desk 
####
Una vez realizada la instalación, el acceso al AItenea-Desk se realiza a través del siguiente link: [http://0.0.0.0:1880/](http://0.0.0.0:1880/), o en su defecto en la IP y puerto que el usuario ha escogido durante el despliegue de la herramienta.

AItenea Node-Desk está compuesto de varios elementos, como puede verse en [Figura 2.1. AItenea Node-Desk](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.a48tr1wd8idg):


IMAGEN 3



* El panel de nodos ([Figura 2.2. Panel de nodos](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.x1f5itxtddze)): se encuentra en el lado izquierdo del lienzo y contiene nodos ya instalados y listos para usar. Aquí están visibles también los nodos específicos de AItenea. Los nodos están divididos en grupos, según su funcionalidad, hay varios grupos disponibles como por ejemplo: common, function, network, etc. Hay un repositorio disponible de donde se pueden instalar más nodos según necesidad. También se pueden construir nuevos nodos siguiendo la metodología de Node-Red.


IMAGEN 4


* El panel de trabajo ([Figura 2.3. Panel de trabajo](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.xu0von1135e4)): es la parte central del lienzo donde se arrastran los nodos y se conectan para que realicen una tarea concreta. Si dicha tarea puede ser reutilizada como subtarea en otro estudio, se pueden crear y guardar subflujos de la siguiente manera: seleccionando la opción Subflow -> Create Subflow en el menú, que creará un subflujo en blanco y lo abrirá en el espacio de trabajo y donde se irán arrastrando los nodos correspondientes, de esta manera se simplifica la visualización. Realizando un doble click sobre un nodo seleccionado, se accede a la información sobre dicho nodo y su configuración. En la parte superior existen las pestañas, para poder tener varios lienzos, para crear distintos flujos. En la parte inferior derecha existe una opción para dar o quitar zoom al lienzo. Es útil en el caso de tener flujos muy extensos.


IMAGEN 5



* El panel de información/Debug ([Figura 2.4. Panel de información](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.4g25i76ecxsa)): en la parte izquierda del lienzo, que ofrece la información sobre el nodo seleccionado. También ofrece información sobre la ejecución de nodos y otros datos de Debug.



IMAGEN 6



* **Pestañas de trabajo:** Los flujos pueden agruparse por pestañas, estas pestañas se pueden editar, borrar o crear al antojo del usuario. Las diferentes pestañas se muestran en la barra superior, justo encima del panel de trabajo. 

* **Deploy y herramientas** ([Figura 2.5. Botón Deploy](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.1wltym88xpyt)): Justo encima del panel informativo se encuentra el Deploy y las herramientas de gestión. Las herramientas de gestión permiten crear agrupaciones de flujos, bloques que representan flujos y también añadir nodos propios de Node-Red desarrollados por la comunidad. El botón de Deploy es fundamental ya que debe ser pulsado para confirmar los cambios realizados en los flujos.



IMAGEN 7



Este botón tiene dos tonos, azul para indicarnos que se han realizado cambios y que debe pulsarse para desplegarlos y gris oscuro, mostrando que el despliegue se ha realizado. 


AItenea Node-Desk funciona según el paradigma de programación de flujo, es decir, las construcciones que realicemos se ejecutarán de izquierda a derecha, donde en el extremo izquierdo se encontrarán las entradas y a la derecha las posibles salidas. AItenea Node-Desk permite usar, en las entradas y en las salidas de la funcionalidad propias de AItenea cualquier bloque de los proporcionados por Node-Red, siempre y cuando exista una coherencia. No obstante en los siguientes párrafos describiremos el uso exclusivo de los bloques de AItenea, vista la funcionalidad principal pondremos un ejemplo de coexistencia entre bloques de Node-Red y los de AItenea. 
Comenzamos aquí una pequeña descripción de cómo construir una funcionalidad o tubería en AItenea Node-Desk.

## 2.2 Crear modelos


Supongamos que deseamos crear un clasificador (modelo clasificador), digamos por ejemplo para el conocido conjunto de datos flor Iris (o conjunto de datos iris de Fisher https://gist.github.com/netj/8836201). Lo primero que debemos tener es el propio conjunto de datos, posteriormente escoger el modelo de clasificación, y por último ejecutar el modelo.
Presentamos a continuación pasos a paso el proceso para construir nuestro clasificador. 


##### 2.2.1. Selección de los datos
 
En la versión actual de AItenea disponemos de tres formas de adquirir este conjunto: bien de un archivo CSV, donde la cabecera debe estar disponible en la primera fila; bien mediante un índice en la conocida base de datos Elasticsearch, pero para esta opción deberíamos tener en un servidor corriendo esta base de datos; y por último mediante un conjunto de datos introducidos a mano. 

Describimos aquí únicamente las dos primeras posibilidades ya que la última solo es recomendable para un conjunto reducido de datos, para pruebas rápidas. 

###### 2.2.1.1.  Selección desde la base de datos

Para cargar un fichero desde una base de datos Elasticsearch se debe usar el nodo From-Elasticsearch, que describimos a continuación ([Figura 2.6. Nodo From Elasticsearch](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.4w2hpdd13ebi)).


IMAGEN 8


Al desplegar el nodo se abre la siguiente ventana, donde se nos piden los datos de conexión a la base de datos (pulsando el símbolo lápiz se abre la ventana de conexión de la base de datos) y deberemos especificar el nombre del nodo en la caja Node Name [Figura 2.7. Nodo From Elasticsearch, autentificación](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.b2j48klg8rvy).


IMAGEN 9



A continuación se selecciona el índice deseado del listado de índices disponibles en nuestra base de datos [Figura 2.8. Nodo From Elasticsearch, selección de índices…](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.4q70jb44s379).


IMAGEN 10



Una vez seleccionado el índice, se despliega automáticamente el listado con las variables disponibles, entre las cuales elegimos las variables predictoras X, y la (las) variables objetivo Y [Figura 2.9. Nodo From Elasticsearch, selección de variables](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.6mevp2m0fba9).


IMAGEN 11


Finalmente confirmamos la configuración pulsando Done, y nuestros datos ya están disponibles como datos de entrada de nuestro modelo. 



###### 2.2.1.2.  Selección desde fichero CSV

En el ejemplo que nos ocupa nuestra elección para recuperar los datos es un archivo CSV por lo cual recurrimos al bloque From-CSV ([Figura 2.10. Nodo From-CSV](https://docs.google.com/document/d/17nXjfgIb6YkRlHJR84BJtloiP9TP4fW2EUEtypmrxyo/edit#bookmark=kix.gijzhzd2ftv8)).


hg
IMAGEN 12
***



***

***
