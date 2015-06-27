DOCUMENTACION DE ARQUITECTURA




                          Documento de Arquitectura de Software
                                          (Totem)



Fecha	Versión	Descripción	Autor
19/06/2015	1.0	Creación del documento	Grupo 6 (Minerva Verdugo, Álvaro Garrido y Sandra Villamizar)
22/06/2015	2.0	Modificación del documento	Grupo 6 (Minerva Verdugo, Álvaro Garrido y Sandra Villamizar)






Tabla de Contenidos
1.	Introducción
1.1	Propósito
1.2	Alcance
1.3	Usuario interesado
1.4	Definiciones, siglas y abreviaturas
1.5	Referencias
1.6	Vista General
2.	Representación Arquitectónica
3.	Metas y restricciones arquitectónicas
4.	Vista de Casos de Uso
4.1	Módulo de ingreso y gestión de roles  
4. 2 Módulo para la gestión  empresas (clientes).
4.3	Módulo para la gestión involucrados en proyectos, así sean empleados de los clientes o de la compañía de software..
4.4	Módulo para la gestión de proyectos..
4.5	Módulo para la gestión de requisitos y reporte.
4.6	Módulo para la gestión casos de uso y reporte. 
4.7	Módulo de Usuarios
4.8	Módulo de Minutas

5	Vista Lógica
5.1	Visión general
5.1.1	Diagrama de Clases
5.2	Realización de los diagramas de secuencia
4.2	Módulo de ingreso y gestión de roles  
4. 2 Módulo para la gestión  empresas (clientes).
5.3	Módulo para la gestión involucrados en proyectos, así sean empleados de los clientes o de la compañía de software..
5.4	Módulo para la gestión de proyectos..
5.5	Módulo para la gestión de requisitos y reporte.
5.6	Módulo para la gestión casos de uso y reporte. 
5.7	Módulo de Usuarios
5.8	Módulo de Minutas
6	Vista de implementación
6.1	Configuración de estándar
6.2	Vista general
6.3	Capas
7	Vista de Datos
7.1	Diagrama Entidad-Relación (ER)
8	Tamaño y Desempeño
9	Calidad
10	Tecnología a utilizar para la implementación 
1.	Introducción

1.1	Propósito
El propósito del documento actual es generar una descripción comprensiva de la arquitectura del sistema Totem, con la intención de capturar y transmitir las decisiones arquitectónicas significativas hechas sobre dicho sistema, definiendo así las bases de la arquitectura a utilizar, con el fin de facilitar las actividades de análisis y toma de nuevas decisiones que pueden llevarse a cabo en un futuro. 

1.2	Alcance
Este documento contiene el diseño elaborado para el sistema Totem, el cual se realizó debido al análisis de los requisitos del proyecto, los cuales cumplen con las características discutidas con el cliente, además de detallar cada uno de los elementos y componentes de alto nivel que integran al software con respecto a los aspectos arquitectónicos del mismo, mostrando en detalle los procesos que conforman dicho sistema. 
El documento está centrado en tres ideas principales
a)	Características generales del diseño
b)	Los requisitos atendidos del diseño
c)	Los modelos y vistas que lo detallan: Estos modelos se muestran a través de diagramas levantados en las fases de análisis y diseño detallados, proporcionando un contexto y a su vez una explicación de sus relaciones, presentados utilizando la notación gráfica de UML.





1.3	Usuarios Interesados
Este documento de Arquitectura de Software (DAS), comprende el diseño y construcción de la aplicación de Totem; el cual puede ser visible por los usuarios que así lo deseen y sirve para los desarrolladores de software que puedan crear a bajo nivel la aplicación usando el lenguaje de programación que seleccionen. 





1.4	Definiciones, siglas y abreviaturas
Nombre	Descripción
DAS	Documento de Arquitectura de Software.
Cliente	Persona que propuso el desarrollo del sistema Totem
Usuario	Persona que utilizara el Sistema Totem para gestionar las actividades.
ASP.NET	Framework utilizado para aplicaciones web.
Macarro	Nombre del sistema.
C#	Lenguaje de programación orientado a objetos.
IIS	Internet Information Services.
Hardware	Todos los dispositivos físicos del computador
Software	Aplicación Informática
CU	Caso de Uso
ER	Entidad Relación
JavaScript	Lenguaje de programación interpretado
AJAX	Es una forma de desarrollo web para crear aplicaciones interactivas.
NUnit	Es un Framework open source de pruebas de unidad para Microsoft. Net














2.	Representación Arquitectónica
Este documento presenta la arquitectura empleado bajo una estructura que se divide en 6 capas las cuales son:
•	Presentación: Esta capa contiene las ventanas de Totem que mostrarán gráficamente la interacción directa con los usuarios y los componentes que conforman el sistema. En ella se aplicara el patrón de diseño MVP, con la cual se podrá comunicar a la capa Lógica de negocios mediante el presentador. 
•	Lógica de negocio: Contiene toda la estructura lógica de la programación, en esta capa se aplican los patrones de diseño comando y método de fábrica. Ella se conecta a la capa de Fuente de Datos.
•	Fuentes de datos: Contiene los recursos necesarios para la conexión con la BD y la búsqueda de datos, esta capa usa los patrones de diseño DAO y single ton.




•	Excepciones: Es una capa vertical que se conecta con todas las demás, contiene todas las excepciones que necesita el sistema, dichas excepciones serán las encargadas de controlar los errores que se produzcan durante la ejecución del sistema.
•	Dominio: Es una capa vertical que se conecta con todas las demás, contiene las clases conceptuales significativas que conforman el sistema. Usa el patrón de diseño método de fábrica.
•	Recursos: Es una capa vertical que se conecta con todas las demás, contiene todos los recursos necesarios del sistema.



<a href="http://s284.photobucket.com/user/MinervaInformatica/media/MVP_zpsdrsoxayi.png.html" target="_blank"><img src="http://i284.photobucket.com/albums/ll8/MinervaInformatica/MVP_zpsdrsoxayi.png" border="0" alt=" photo MVP_zpsdrsoxayi.png"/></a>




Los módulos en los cuales se divide el sistema son:
4.3	Módulo de ingreso y gestión de roles  
4. 2 Módulo para la gestión  empresas (clientes).
5.9	Módulo para la gestión involucrados en proyectos, así sean empleados de los clientes o de la compañía de software..
5.10	Módulo para la gestión de proyectos..
5.11	Módulo para la gestión de requisitos y reporte.
5.12	Módulo para la gestión casos de uso y reporte. 
5.13	Módulo de Usuarios
5.14	Módulo de Minutas
Más adelante se especificará su función en Totem.

3.	Metas y Restricciones arquitectónicas 
Con la implementación de la arquitectura mencionada anteriormente se busca:
•	El desarrollo de una aplicación de alto nivel.
•	Que sea lo suficientemente robusta y portable para que pueda crecer en el tiempo sin ningún inconveniente.
•	De fácil distribución.
•	Legible en cuanto a la programación.
•	De fácil instalación en un servidor IIS.
Tiene como restricciones el uso del entorno de desarrollo Visual Studio y su programación implementando el lenguaje asp.net, además de utilizar como manejador de base de datos SQL Server 2013 y el servidor IIS.
Por último se tiene como meta logar que el sistema Macarro, se ejecute sin ningún inconveniente en cualquier navegador web, con la finalidad de satisfacer a un alto porcentaje de usuarios.
4.	Vista de Casos de Uso
A continuación se muestra los pasos o actividades que se realizan para llevar a cabo los procesos necesarios por cada módulo del proyecto.




5.	Vista de Casos de Uso
A continuación se muestra los pasos o actividades que se realizan para llevar a cabo los procesos necesarios por cada módulo del proyecto.




1.	Vista lógica
5.1. Visión general
5.1.1 Diagrama de Clases
A continuación se muestra a partir de un diagrama usando la notificación UML la estructura del sistema, reflejando así sus clases y relaciones.
Gestion de Casos de Uso y Reporte




<a href="http://s284.photobucket.com/user/MinervaInformatica/media/DiagramadeClasesModulo6_zps4c0q2iem.png.html" target="_blank"><img src="http://i284.photobucket.com/albums/ll8/MinervaInformatica/DiagramadeClasesModulo6_zps4c0q2iem.png" border="0" alt=" photo DiagramadeClasesModulo6_zps4c0q2iem.png"/></a>



DIAGRAMAS DE SECUENCIAS


AGREGAR ACTOR
 
<a href="http://s284.photobucket.com/user/MinervaInformatica/media/Agregar%20Actor_zpsv7r8v8cs.png.html" target="_blank"><img src="http://i284.photobucket.com/albums/ll8/MinervaInformatica/Agregar%20Actor_zpsv7r8v8cs.png" border="0" alt=" photo Agregar Actor_zpsv7r8v8cs.png"/></a>




ELIMINAR ACTOR


<a href="http://s284.photobucket.com/user/MinervaInformatica/media/Diagramas%20de%20Secuencia%20Eliminar%20Actor_zpszdi2flvd.png.html" target="_blank"><img src="http://i284.photobucket.com/albums/ll8/MinervaInformatica/Diagramas%20de%20Secuencia%20Eliminar%20Actor_zpszdi2flvd.png" border="0" alt=" photo Diagramas de Secuencia Eliminar Actor_zpszdi2flvd.png"/></a>



ELIMINAR CASO DE USO


<a href="http://s284.photobucket.com/user/MinervaInformatica/media/Diagramas%20de%20Secuencia%20Eliminar%20Caso%20de%20Uso_zpsh0ip9rqo.png.html" target="_blank"><img src="http://i284.photobucket.com/albums/ll8/MinervaInformatica/Diagramas%20de%20Secuencia%20Eliminar%20Caso%20de%20Uso_zpsh0ip9rqo.png" border="0" alt=" photo Diagramas de Secuencia Eliminar Caso de Uso_zpsh0ip9rqo.png"/></a>


CONSULTAR ACTORES

<a href="http://s284.photobucket.com/user/MinervaInformatica/media/ConsultarActoresR_zpsxloenshw.jpg.html" target="_blank"><img src="http://i284.photobucket.com/albums/ll8/MinervaInformatica/ConsultarActoresR_zpsxloenshw.jpg" border="0" alt=" photo ConsultarActoresR_zpsxloenshw.jpg"/></a>



MODIFICAR ACTOR

<a href="http://s284.photobucket.com/user/MinervaInformatica/media/Diagramas%20de%20Secuencia%20Modificar%20Actor_zpswctpozhx.jpg.html" target="_blank"><img src="http://i284.photobucket.com/albums/ll8/MinervaInformatica/Diagramas%20de%20Secuencia%20Modificar%20Actor_zpswctpozhx.jpg" border="0" alt=" photo Diagramas de Secuencia Modificar Actor_zpswctpozhx.jpg"/></a>