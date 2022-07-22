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



![IMAGEN 1](https://photos.google.com/search/_tra_/photo/AF1QipN9zEsfrIVLYZIsA4eKC_pYgsqzG9lV9ul4MmR6)



* Iniciar Django y Redis. Situados en el directorio raíz ejecutamos:

***



***

***
