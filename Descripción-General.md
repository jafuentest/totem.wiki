

###Perspectiva del Producto
====

This subsection of the SRS should put the product into perspective with other related products. If the product is independent and totally self-contained, it should be so stated here. If the SRS defines a product that is a component of a larger system, as frequently occurs, then this subsection should relate the requirements of that larger system to functionality of the software and should identify interfaces between that system and the software.
A block diagram showing the major components of the larger system, interconnections, and external inter- faces can be helpful.
This subsection should also describe how the software operates inside various constraints. For example, these constraints could include
a) System interfaces;
b) User interfaces;
c) Hardware interfaces;
d) Software interfaces;
e) Communications interfaces;
f) Memory;
g) Operations;
h) Site adaptation requirements.
###Funciones del Producto
====
Las funcionalidades del software se listan a continuación: 

* Gestionar la recuperación de claves y usuarios
* Gestionar el inicio y cierre de sesión de usuarios
* Gestionar las empresas cliente y sus contactos.
* Gestionar el personal involucrado en los proyectos.
* Gestionar la creación y estatus de los proyectos
* Generar el documento ERS de un proyecto específico
* Generar la factura del proyecto acorde al avance del mismo
* Gestionar los requerimientos funcionales relacionados a un proyecto
* Gestionar los casos de uso con la plantilla definida
* Gestionar los usuarios que utilizan el sistema 
* Gestionar las minutas relacionadas a las reuniones y proyectos

### Características del Usuario
====

El sistema será desarrollado para profesionales en el área de la tecnología, que trabajarán en los proyectos de software; deberán tener conocimientos básicos de manejo de herramientas web, también deberán conocer los componentes relacionados a la documentación de proyectos de software y entender cómo se realizan cada uno de ellos.

###Restricciones
=====

This subsection of the SRS should provide a general description of any other items that will limit the devel- oper’s options. These include
a) Regulatory policies;
b) Hardware limitations (e.g., signal timing requirements);
c) Interfaces to other applications;
d) Parallel operation;
e) Audit functions;
f) Control functions;
g) Higher-order language requirements;
h) Signal handshake protocols (e.g., XON-XOFF, ACK-NACK);
i) Reliability requirements;
j) Criticality of the application;
k) Safety and security considerations.

###Asunciones y Dependencias
===

This subsection of the SRS should list each of the factors that affect the requirements stated in the SRS. These factors are not design constraints on the software but are, rather, any changes to them that can affect the requirements in the SRS. For example, an assumption may be that a specific operating system will be available on the hardware designated for the software product. If, in fact, the operating system is not avail- able, the SRS would then have to change accordingly.