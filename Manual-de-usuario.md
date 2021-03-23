# Manual de Usuario

## Tabla de contenido
- [Inicio](#Recomendaciones)

- [Instalación](#Instalación)

- [Inicio Aplicación](#Inicio-Aplicacion)



## Recomendaciones

Antes de empezar con la aplicación de inventario, asegúrese de que su equipo PC cumpla los siguientes requisitos del sistema como lo son:

- poseer una versión de Java 8.0 instalada en el sistema
- Contar con un motor de base de datos como lo es MySQL donde la versión recomendada seria la 8.0 o 8.0.23.
- Compruebe que su equipo cuente con conexión a internet, ya sea por uso de wifi o conexión directa.

## Instalación 

Antes de empezar a utilizar el programa, asegúrese de que su equipo cumpla con los requisitos anteriormente mencionados en las recomendaciones antes de proceder a la sección de inicio rápido, si este no es el caso es posible que primero deba realizar la instalación previa de los siguientes programas.


 ### Java 8.0 

Java es un lenguaje de programación y una plataforma informática, siendo necesaria ya que muchas aplicaciones y sitios web no funcionan a menos que java se encuentre instalado, entre los cuales se encuentra la aplicación de inventario, donde se recomienda instalar la versión mas reciente de Java ya que esta suele contener mejoras importantes con respecto al rendimiento, estabilidad y seguridad de la aplicación.
     

 - Recuerda verificar que tu equipo cumpla con los [requisitos](https://www.java.com/es/download/help/sysreq_es.html) necesarios antes de instalar Java. 


- Instalar [JAVA](https://www.java.com/es/download/ie_manual.jsp).




### MySQL Workbench 

MySQL Workbench es una herramienta visual para diseñar, desarrollar y administrar bases de datos, proporcionando una consola visual para administrar fácilmente los entornos MySQL y obtener una mejor visibilidad de las bases de datos, entre otros.

MySQL también nos permite configurar servidores, administrar usuarios, realizar copias de seguridad y recuperación, inspeccionar datos de auditoría y comprobar el estado de la base de datos. 

- Recuerda verificar que tu equipo cumpla con los [requisitos](https://dev.mysql.com/doc/workbench/en/wb-requirements.html) necesarios antes de instalar MySQL. 

- Instalar [MySQL Workbench](https://www.mysql.com/products/workbench/).



## Inicio Aplicación

#### Menú Principal

Al iniciar la aplicación se le presentaran al usuario tres diferentes botones con los nombres de "Categoría", "Inventario" y "Ventas" que le brindaran al usuario acceso a las diferentes tablas de la base de datos del inventario, como se representa a continuación.

<p align="center">

<img src="https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/inicio.PNG">

</p>

#### Tablas de datos

Después de dar click en alguna de las diferentes opciones del menú principal, se dará paso a una de las tres diferentes tablas de la aplicación donde se verán reflejados los datos almacenados en la aplicación y donde el usuario será libre de interactuar con la base de datos usando los botones de "Nuevo", "Editar" y "Eliminar".

<p align="center">

<img src="https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/bd.PNG">

</p>


#### Modificación de datos 

Una vez el usuario se encuentre en alguna de las tres bases de datos "Categoría", "Inventario" o "Ventas", se encontrara con tres distintos botones "Nuevo", "Editar" y "Eliminar" los cuales le permitirán al usuario interactuar con los datos de la base de datos como se explicara a continuación.

- Ingresar datos:

![Nuevo](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/nuevo.PNG)

Para el ingreso de nuevos datos dentro de las tablas de datos el usuario debe dar click en el botón de "Nuevo" como se muestra en la imagen y digitar los datos que desea ingresar el usuario dependiendo de la base de datos en la que se encuentre.

  *Importante*: Para poder registrar una nueva "Venta", el producto debe ya estar registrado en el "Inventario", de mismo modo para registrar un producto este debe de pertenecer a una "Categoría" ya existente.

- Eliminar datos:
  
![Eliminar](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/eliminar.PNG)

Para la eliminación de datos dentro de alguna de las tablas de datos, el usuario debe dar click en el botón de "Eliminar" que se encuentra al frente del dato que desea borrar dependiendo de la base de datos en la que se encuentre.

*Importante*: Para poder borrar un dato de la tabla de "Categoría" ningún producto del "Inventario" debe de estar registrado con esa "Categoria".


- Editar datos:

![Editar](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/editar.PNG)

Para editar los datos dentro de las tablas de datos el usuario debe dar click en el botón de "Editar" que se encuentra al frente de los datos de la tabla
lo que le permitirá modificar toda la información correspondiente con respecto a los datos de la tabla en la que se encuentre ya sea "Categoría", "Inventario" o "Ventas".
