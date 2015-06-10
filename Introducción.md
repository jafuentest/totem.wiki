
###Próposito
====

El propósito de este wiki es informar y documentar las funcionalidades, requisitos y requerimientos del software Totem, la documentación esta realizada para ser leída por los desarrolladores del software Totem y cualquiera que encuentre interés en esta herramienta. 

###Alcance
====

El sistema producto de este desarrollo será llamado Totem. El mismo es un sistema que pretende automatizar la gestión de la documentación, relacionada a un proyecto de software, en una empresa de desarrollo de software. Se encargará de la gestión de proyectos con los componentes de documentación relacionados; requerimientos funcionales, casos de uso, minutas de reuniones, personas involucradas en el proyecto, tanto empleados de la empresa de desarrollo, como clientes y empresas a los que se les realiza el proyecto. La herramienta permitirá la gestión de los usuarios que utilizan el sistema, también incluirá funcionalidades para emitir facturas y reportes del proyecto relacionados a sus componentes. No realizará reportes de avances, más que cuando se emita la factura, se revisará el avance de los requerimientos funcionales completados en ese proyecto y se calculará un porcentaje de avance para calcular el monto de la factura. Todo esto con la finalidad de facilitar la gestión de la documentación en proyectos de software.


###Personal Involucrado
====

#### Entrega 1
| Nombre        | Responsabilidad           | Modulo  |
| ------------- |:-------------:| -----:|
|Álvaro Garrido | Inicio de Sesión y Recuperación de Clave |  1| 
|Minerva Verdugo| Inicio de Sesión y Recuperación de Clave    |    1| 
| Sandra Villamizar| Inicio de Sesión y Recuperación de Clave     |     1|
| Wolfgang Dielingen  | Gestión de Empresas y Clientes |  2|
|  Boris Treccani  |  Gestión de Empresas y Clientes |    2|
| Eduardo Pacheco|   Gestión de Empresas y Clientes  |     2|
|Alberto Da Silva  |  Gestión de Involucrados en Proyectos|  3|
|Argenis Rodríguez  |   Gestión de Involucrados en Proyectos |    3|
|Scheryl Palencia|     Gestión de Involucrados en Proyectos  |     3|
| Miguel Graterol   | Gestión de Proyectos |  4|
| Manuel Pacheco | Gestión de Proyectos  |    4|
| Johan Plasencia|  Gestión de Proyectos    |     4|
|Robert Galeano| Gestión de Requerimientos y Reportes|  5|
|Alejandro García |  Gestión de Requerimientos y Reportes  |    5|
|Carlos Unda |   Gestión de Requerimientos y Reportes  |     5|
|Juan Fuentes | Gestión de Casos de Usos y Reportes |  6|
|Teddy Sears | Gestión de Casos de Usos y Reportes  |    6|
|  Santiago Bernal |   Gestión de Usuarios y Roles   |     7|
|    Carlos Lozano   | Gestión de Usuarios y Roles  |  7|
|     Samuel Villegas|  Gestión de Usuarios y Roles |    7|
|César Contreras |    Gestión de Minutas y Reportes |     8|
|María Vargas |  Gestión de Minutas y Reportes  |  8|


#### Entrega 2:
| Nombre        | Responsabilidad           | Modulo  |
| ------------- |:-------------:| -----:|
|Álvaro Garrido |  |  | 
|Minerva Verdugo|    |    | 
| Sandra Villamizar|    |     |
| Wolfgang Dielingen  |  |  |
|  Boris Treccani  |   |    |
| Eduardo Pacheco|     |     |
|Alberto Da Silva  |  |  |
|Argenis Rodríguez  |  |    |
|Scheryl Palencia|      |     |
|Miguel Graterol|Gestión de Proyectos|4|
|Manuel Pacheco |Gestión de Proyectos|4|
|Johan Plasencia|Gestión de Proyectos|4|
|Robert Galeano| |  |
|Alejandro García |    |    |
|Carlos Unda |     |     |
|Juan Fuentes |  |  |
|Teddy Sears |   |    |
|  Santiago Bernal |   Inicio de Sesión y Recuperación de Clave   |     1|
|    Carlos Lozano   | Inicio de Sesión y Recuperación de Clave |  1|
|     Samuel Villegas|  Inicio de Sesión y Recuperación de Clave |    1|
|César Contreras |   Gestión de Minutas y Reportes   |   8  |
|María Vargas |   Gestión de Minutas y Reportes  | 8 |



#### Entrega 3:
| Nombre        | Responsabilidad           | Modulo  |
| ------------- |:-------------:| -----:|
|Álvaro Garrido |  |  | 
|Minerva Verdugo|    |    | 
| Sandra Villamizar|    |     |
| Wolfgang Dielingen  |  |  |
|  Boris Treccani  |   |    |
| Eduardo Pacheco|     |     |
|Alberto Da Silva  |  |  |
|Argenis Rodríguez  |  |    |
|Scheryl Palencia|      |     |
|Miguel Graterol|Gestión de Minutas y Reportes|8|
|Manuel Pacheco |Gestión de Minutas y Reportes|8|
|Johan Plasencia|Gestión de Minutas y Reportes|8|
|Robert Galeano| |  |
|Alejandro García |    |    |
|Carlos Unda |     |     |
|Juan Fuentes |  |  |
|Teddy Sears |   |    |
|  Santiago Bernal |   Gestión de Requerimientos y Reportes   |     5|
|    Carlos Lozano   | Gestión de Requerimientos y Reportes |  5|
|     Samuel Villegas| Gestión de Requerimientos y Reportes |    5|
|César Contreras |    |     |
|María Vargas |   |  |


###Definiciones, Acrónimos y Abreviaciones
=====

**Usuario:** El usuario es empleado de Totem y tiene cierto rol en la empresa de desarrollo

**Administrador:** El administrador es un empleado de Totem y tiene un rol de administrador del sistema

**Cliente:** El cliente es una persona relacionada a una empresa 

**Empresa:** Un ente jurídico al que se le asignan proyectos y se le factura

**Factura:** Una impresión de la cantidad de dinero que debe pagar el cliente de cierta empresa dependiendo del avance del proyecto

**ERS(Especificación de Requisitos de Software):** Es un conjunto de recomendaciones para la especificación de los requerimiento o requisitos de software el cuál tiene como producto final la documentación de los acuerdos entre el cliente y el grupo de desarrollo para así cumplir con la totalidad de exigencias estipuladas.

**Proyecto:** Es una planificación que consiste en un conjunto de actividades que se encuentran interrelacionadas y coordinadas.

**Minuta:** Apuntación que por escrito se hace de algo para tenerlo presente.

**Caso de uso:** Es una descripción de los pasos o las actividades que deberán realizarse para llevar a cabo algún proceso.

**Requerimiento Funcional:** Describen la interacción entre el sistema y su ambiente independientemente de su implementación.

**Requerimiento no Funcional:** Describen aspectos del sistema que son visibles por el usuario que no incluyen una relación directa con el comportamiento funcional del sistema. Los requerimientos no funcionales incluyen restricciones como el tiempo de respuesta (desempeño), la precisión, recursos consumidos, seguridad, etc.

**BD (Base de Datos):** Es un conjunto de datos relacionados entre sí y almacenados sistemáticamente para su posterior uso.

**Gestión o Gestionar:** En este sistema específico se refiere a las operaciones CRUD es decir Agregar, Consultar, Modificar, Eliminar y dependiendo del caso Activar e Inactivar.

###Referencias
===

| Título        | Fuente   | Fecha Publicación  | Organización
| ------------- |:-------------:| :-----:|:-----:|
|    **IEEE Recommended Practice for Software Requirements Specifications**  | 	[IEEE-SA](https://www.google.com) |  25-Junio-1998| IEEE |
|      **TOTEM PROYECTO DE DESARROLLO DE SOFTWARE 1415B**   |      |   25-Marzo-2015     |  CARLO MAGURNO, Trascend  |



###Resumen 
====

El resto de la documentación en el wiki, incluye la descripción detallada del software, perspectiva del producto, funcionalidades de la herramienta, características del usuario, las restricciones, asunciones y dependencias. También la especificación de los requerimientos funcionales, requerimientos no funcionales, casos de uso, diagramas de casos de uso y diagramas de actividades relacionados al software Totem, organizados por módulos del sistema.