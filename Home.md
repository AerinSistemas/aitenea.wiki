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
      
R**UN mkdir /opt/aitenea/data/csv/**


***



***

***
