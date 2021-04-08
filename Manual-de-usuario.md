# Manual de Usuario

## Tabla de contenido
- [Inicio](#Recomendaciones)

- [Instalación](#Instalación)

- [Inicio Aplicación](#Inicio-Aplicación)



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

### Menú Principal

Al iniciar la aplicación se le presentaran al usuario tres diferentes botones con los nombres de "Categoría", "Inventario" y "Ventas" que le brindaran al usuario acceso a las diferentes tablas de la base de datos del inventario, como se representa a continuación.
 


![menu](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/menu.png?raw=true)




### Diferentes Interfases Graficas  

Después de dar click en alguna de las diferentes opciones del menú principal, se dará paso a una de las tres diferentes tablas de la aplicación donde se verán reflejados los datos almacenados en la aplicación y donde el usuario será libre de interactuar con la base de datos usando los botones de "Nuevo", "Editar" y "Eliminar".

![categorias](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/categorias.png?raw=true)

![inventario](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/inventario.png?raw=true)

![ventas](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/ventas.png?raw=true)


 
### Modificación de datos

Una vez el usuario se encuentre en alguna de las tres bases de datos "Categoría", "Inventario" o "Ventas", se encontrará con cuatro distintos botones "Nuevo", "Editar",” Consultar” y "Eliminar" los cuales le permitirán al usuario interactuar con los datos de la base de datos (la única excepción a esto es la interfaz de “Ventas” que cuenta con solo 3 botones, al no contar con el botón de “Editar”).

![botones](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/botones.png?raw=true)
 
### Ingresar datos:

![btnNuevo](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/btnNuevo.png?raw=true)


• Para el ingreso de nuevos datos dentro de las tablas de datos el usuario debe dar click en el botón de "Nuevo" que se encuentra en la parte superior de las distintas interfaces, lo que le brindara acceso a una nueva ventana como se muestra en las  siguientes imágenes, donde el usuario podrá digitar los datos que desea ingresar dependiendo de la interfaz en la que se encuentre.

![NewCategoria](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/NewCategoria.png?raw=true)
 
• En la interfaz de categoría los datos solicitados son:

        o Código: Identificador único de la categoría.
        o Categoría: Nombre de la categoría.
        o Descripción:  Pequeño texto descriptivo de la categoría.   

![NewInventario](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/NewInventario.png?raw=true)
 
• En la interfaz de inventario los datos solicitados son:
        
        o Código: Identificador único del producto en el inventario.
        o Código categoría: Identificador de la categoría a la que pertenece el producto.
        o Producto: Nombre identificador del producto.
        o Stock: Cantidad disponible del producto.
        o Precio Unitario: Precio por el cual se vende el producto por unidad.


![NewVenta](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/NewVenta.png?raw=true)
 
• En la interfaz de Ventas nos encontramos con dos botones extras los cuales son “calcular” el cual nos ayuda a determinar el total de la venta siempre y cuando encuentre datos en el “Precio unitario” y en “Cantidad”.

• El otro botón con el que nos encontramos es el de “Consultar” el cual nos ayudara a traer la información que necesitamos de nuestro “Inventario” sobre algún producto que solicitemos, por lo tanto, los datos que debemos digitar son:

        o Código producto: Identificador único del producto en el inventario.
        o Producto: Nombre identificador del producto (Se obtiene con el Código del producto).
        o Stock: Cantidad disponible del producto (Se obtiene con el Código del producto).
        o Precio Unitario: Precio por el cual se vende el producto por unidad (Se obtiene con el Código del producto).

![NewVenta2](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/NewVenta2.png?raw=true)

        o Código venta: Identificador único de la venta.
        o Cantidad: Cantidad del producto que deseamos (No puede ser mayos al “Stock o la aplicación no dejara al usuario calcular el total”).
        o Total: El total a pagar por la compra del producto (Se obtiene al oprimir “Calcular”, siempre y cuando se encuentren los datos “Precio unitario” y “Cantidad”). 



### Editar datos:
 
![btnEditar](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/btnEditar.png?raw=true)

Para editar los datos dentro de las tablas de datos el usuario debe dar click en el botón de "Editar" que se encuentra en la parte superior de la interfaz lo que le permitirá al usuario entrar a la interfaz de “Editar” la cual le permite modificar toda la información correspondiente con respecto a los datos de la tabla en la que se encuentre ya sea "Categoría" o "Inventario" (Ventas es la única interfaz que no cuenta con el botón de “Editar”).

![EditCategoria](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/EditCategoria.png?raw=true)

• En la interfaz de Categorías  nos encontramos con dos botones los cuales son “consultar” el cual nos ayuda a solicitar los datos de la categoría siempre y cuando encuentre datos en el “Código”.

• El otro botón que encontramos es el de “Editar”, el cual nos permite guardar los cambios realizados en la “categoría” y en la descripción.

![EditInventario](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/EditInventario.png?raw=true)

• En la interfaz de Inventario nos encontramos con dos botones los cuales son “consultar” el cual nos ayuda a solicitar los datos de la categoría siempre y cuando encuentre datos en el “Código”.

• El otro botón que encontramos es el de “Editar”, el cual nos permite guardar los cambios realizados en el “Código categoría”, “Producto”, “Stock” y “Precio unitario”.


### Buscar datos:
 
![btnConsultar](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/btnConsultar.png?raw=true)

Para consultar los datos dentro de las tablas de datos el usuario debe dar click en el botón de "Consultar" el cual le permitirá consultar toda la información correspondiente con respecto a los datos de la tabla en la que se encuentre ya sea "Categoría", "Inventario" o "Ventas".
 
![buscarCategoria](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/buscarCategoria.png?raw=true)

• En la interfaz de Categoría solicitara los datos “categoría” y “descripción” de la categoría siempre y cuando encuentre datos en el “Código”.

![buscarInventario](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/buscarInventario.png?raw=true)
 
• En la interfaz de Inventario solicitara los datos “Código categoría”, “Producto”, “Stock” y “Precio unitario” del producto siempre y cuando encuentre datos en el “Código”.

![buscarVentas](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/buscarVentas.png?raw=true)
 
• En la interfaz de Ventas solicitara los datos “Código producto”, “Producto”, “Precio unitario”, “Cantidad” y “Total” de la venta siempre y cuando encuentre datos en el “Código”.

### Eliminar datos:

![btnEliminar](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/btnEliminar.png?raw=true)
 
Para la eliminación de datos dentro de alguna de las tablas de datos, el usuario debe dar click en el botón de "Eliminar" en la parte superior de las interfaces, que le permitirá al usuario eliminar dato de la base de datos.
Importante: Para poder borrar un dato de la tabla de "Categoría" ningún producto del "Inventario" debe de estar registrado con esa "Categoría", de igual modo para poder borrar un dato de “Inventario” este no debe de estar registrado en ninguna venta.

![borrarCategoria](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/borrarCategoria.png?raw=true)

• En la interfaz de Categorías  nos encontramos con dos botones los cuales son “consultar” el cual nos ayuda a solicitar los datos de la categoría siempre y cuando encuentre datos en el “Código”.

• El otro botón que encontramos es el de “Eliminar”, el cual nos permite eliminar los datos de la base de datos.

![borrarInventario](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/borrarInventario.png?raw=true)
 
• En la interfaz de Inventario nos encontramos con dos botones los cuales son “consultar” el cual nos ayuda a solicitar los datos de la categoría siempre y cuando encuentre datos en el “Código”.

• El otro botón que encontramos es el de “Eliminar”, el cual nos permite eliminar los datos del producto como lo son “Código”, “Código categoría”, “Producto”, “Stock” y “Precio unitario”.

![borrarVentas](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/borrarVentas.png?raw=true)
 
• En la interfaz de Ventas nos encontramos con dos botones los cuales son “consultar” el cual nos ayuda a solicitar los datos de la categoría siempre y cuando encuentre datos en el “Código”.

• El otro botón que encontramos es el de “Eliminar”, el cual nos permite eliminar los datos del producto como lo son “Código”, “Código producto”, “Producto”, “Stock”, “Precio unitario”, “Cantidad” y “Total”.


### Extras

• Un botón muy común en la aplicación es el botón de “Volver” el cual le permitirá al usuario retroceder a la anterior interfaz de la aplicación.

![btnVolver](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/btnVolver.png?raw=true)
 
• Al completar una tarea con éxito (Insertar, Eliminar, Consultar o Editar), la aplicación le mostrara un mensaje al usuario confirmando que la operación salió correctamente.
 
![mensaje1](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/mensaje1.png?raw=true)

• Al fallar una tarea (Insertar, Eliminar, Consultar o Editar), la aplicación le mostrara un mensaje al usuario mencionando que la operación salió mal.

![mensajeError](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Img/mensajeError.png?raw=true)
