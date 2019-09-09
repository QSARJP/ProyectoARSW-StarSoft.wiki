# Synchdrive

# Integrantes
* [Julian Benitez](https://github.com/julianbenitez99)
* [Luis Pizza](https://github.com/luis572)
* [Juan Ospina](https://github.com/QSARJP)

# Resumen
Actualmente se ofrece una gran variedad de aplicaciones que proporcionan el servicio de transporte contactando a los pasajeros con los vehículos registrados en sus plataformas. Esto resulta beneficioso tanto para el conductor generando utilidades con su automóvil, como para el pasajero que pueden viajar a gusto. El problema radica en que la mayoría de los conductores y usuarios manejan dos o más de las aplicaciones móviles disponibles, les resulta tedioso tener que abrir y cerrar las aplicaciones, en el caso de los usuarios para comparar precios, servicios y solicitar diversos servicios, como para los conductores a la hora de buscar y aceptar los servicios. Tomando en cuenta esta problemática surgió Synchdrive una aplicación web en donde los diferentes usuarios podrán interactuar con las diferentes aplicaciones de transporte en las que estén registrados para poder así tomar la mejor decisión en cuanto al servicio que se requiera según el caso.

# Descripción 
Hoy en día, al existir una cantidad significa de oferta y demanda sobre aplicaciones de transporte, para las personas no es conveniente estar registrado en solo una de ellas si se quiere buscar algún tipo de beneficio, como lo son costo, calidad y tiempo. Por lo cual, ellos recurren a utilizar más de una aplicación y el cambio constante de estas genera perdida de tiempo, operabilidad y oportunidades. Con respecto a los conductores, ellos están en constante búsqueda de servicios pero al existir tantas aplicaciones les queda muy difícil encontrar el  mejor servicio lo mismo sucede con los usuarios, al requerir un vehículo no tienen en cuenta cual es la aplicación que le pueda brindar un mejor  tiempo de respuesta. por lo cual es necesario encontrar el modo de unificar todos los servicios. 
Synchdrive lo que le brinda a los usuarios es una nueva forma de buscar servicios de transporte sin necesidad de perder oportunidades. Teniendo alianzas estratégicas  con las diferentes empresas de servicio de movilidad poder brindarles a los usuarios un panorama donde se puedan cumplir con todos los requisitos importantes para cada uno de ellos.
Por lo cual Synchdrive tiene tres objetivos claros, el primero ofrecer a los usuarios diferentes alternativas de servicio de acuerdo a los distintos filtros que el usuario disponga. El segundo es garantizar que los conductores puedan disponer y ofrecer  de manera oportuna servicios de transporte, siempre y cuando se cumpla con las diferentes elecciones que se realicen en la plataforma, y por último,  Starsoft tiene claro cuales son los inconvenientes que presentan los estudiantes de la Escuela Colombiana de Ingeniería Julio Garavito al momento de desplazarse hacia la institución. Por lo cual en la aplicación Synchdrive se les va a brindar un espacio para que su movilidad tenga el panorama completo en tiempo real de los diferentes usuarios que se dirigen a la universidad y pongan a disposición su vehículo para prestar el servicio de transporte.
Ya teniendo en cuenta estos objetivos, Synchdrive necesitará entablar canal de comunicación con las diferentes empresas de servicio de transporte móvil, para esto se realizará por medio de la arquitectura REST. 

UBER, CABIFY, INDRIVE, DIDI: proporcionará información en tiempo real  de los conductores, posicion , modelo de auto , tarifa de una carrera de acuerdo con la posición actual  y el destino que  elija el usuario así como la información del usuario que quiera adquirir el servicio.

A continuación se prestara el modelo de componentes con el fin de ver cómo se comunica la aplicación con todos sus recursos:

![](https://github.com/QSARJP/ProyectoARSW-StarSoft/blob/master/recursos/media/modeloComponentes.png)

Idea del diseño visual
![](https://github.com/QSARJP/ProyectoARSW-StarSoft/blob/master/recursos/media/2019-09-05-22-34-58.gif)

El modo en que Synchdrive va generar ingresos, depende exclusivamente de las alianzas con las empresas de servicio de trasporte móviles. Ya que al ser un intermediario de servicios no se puede cobrar una suma exorbitante a los usuarios que estén registrados en la plataforma. Por lo cual se realizará diferentes negociaciones con cada una de las empresas para llegar un acuerdo en el número de servicios que se les brinde a usuarios desde nuestra plataforma y el valor que se podría llegar a tener. También se les cobrara a las empresas que quieran tener prioridades con respecto a los servicios ya sean por posición de las ofertas o por búsqueda prioritaria.

Una proyección sencilla en donde se cobra a cada una de las empresas que se presta el servicio 50 pesos por recorrido realizado mediante nuestra plataforma obtendremos la siguiente proyección,cabe resaltar que se tiene en cuenta el nuemro de usuarios por aplicación, por lo que se supone que uber es el que mas requiere servicios en el día con un total de 1000 y así sucesivamente hasta Didi con 350.

![](https://github.com/QSARJP/ProyectoARSW-StarSoft/blob/master/recursos/media/proyeccion.png)

Además de eso se podrá tener la opción de colocar anuncios en las páginas con el fin de dar soporte a la operación, claro está que no tiene como objetivo sobrecargar la aplicación, sino algo en donde no interfiera con la operación de los servicios de transporte. Ya que la principal fuente de monetización será el cobro por los servicios prestados a las empresas.

Con respecto a las personas de la escuela solamente estarán en presencia de los anuncios en la app ya que el proyecto podrá beneficiar a todos los estudiantes de la escuela colombiana de ingeniería que están perjudicados por la movilidad en Bogotá.

# Historias de usuario.

* Enlace a [Taiga.](https://tree.taiga.io/project/qsarjp-proyectoarsw-starsoft/backlog)