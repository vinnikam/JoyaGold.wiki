## Joya Gold - La tienda

La tienda **JoyaGold **es un sistema web para gestionar productos para un sistema de ventas. 
Se construye con 2 componentes BackEnd y FrontEnd

### BackEnd

El BackEnd usando el framework SpringBoot, usando lenguaje java. La persistencia del Backend usa motor de base de datos Oracle XE que se dispone sobre una imagen de Docker.  
En el back se construye un API rest para realizar las operaciones que permite gestionar el componente Producto, y estas operaciones se verifican con la herramienta PostMan.

### FrontEnd

El componente front se desarrolla usando del framework Angular para el acceso a las operaciones (API-Rest) disponibles desde el BackEnd. 
Para efectos de la visualización se complementa la parte WEB de esta solución usando el framework PrimeNG y BootStrap. 

Esta versión no implementa métodos de autenticación ni autorización, se espera realizarlo en siguientes versiones.  

_**El presente proyecto es de carácter didáctico y se usa como referente para soluciones posteriores**_