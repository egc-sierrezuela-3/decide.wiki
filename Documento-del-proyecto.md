# Documento del proyecto
El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este modelo de portada para el documento del proyecto y alójelo en su repositorio o en una página del wiki de la asignatura.

Debe ser un documento elaborado en formato [wiki].

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el wiki de la asignatura o bien en el repositorio del proyecto usando para ello el lenguaje de markdown que ofrece github.

Tenga en cuenta los siguientes comentarios generales:
* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo markdown

# Apartados del documento

## Indicadores del proyecto
(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo| Horas 	| Commits| LoC| Test| Issues| Incremento|
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| García Cáceres María| XX | XX | XX | [5](https://github.com/egc-sierrezuela-3/decide/tree/test/visualizer-2) | [7](https://github.com/egc-sierrezuela-3/decide/issues?q=is%3Aissue+assignee%3Amargarcac1+is%3Aclosed) | [ Módulo visualización](https://github.com/egc-sierrezuela-3/decide/projects/3) |
| Gutierrez Ceballos Pablo | XX | XX | XX | XX | XX | XX |
| Parrado Gordón Raúl | XX | XX | XX | XX | XX | XX |
| Roldán Cadena Jesús | XX | XX | XX | XX | XX | XX |
| Torres Gómez Lucía | XX | XX | XX | XX | XX | XX |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* [Nombre del equipo](yo quese.com): breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

## Descripción del sistema (1.500 palabras aproximadamente)
El sistema desarrollado se trata de una aplicación derivada de la plataforma de voto electrónico Decide, ubicado en [este repositorio](https://github.com/wadobo/decide) 

Tal y como se menciona en dicho repositorio, Decide _“se trata de un proyecto educativo, pensado para el estudio de sistemas de votación, por lo que prima la simplicidad por encima de la eficiencia cuando sea posible”_. 

### Descripción a nivel arquitectónico
Decide es una aplicación desarrollada en Python mediante el framework Django, siguiendo una estructura arquitectónica muy similar al patrón Modelo-Vista-Controlador (MVC). En el caso de Decide se sigue un patrón basado en Model-Template-View (MTV), en el que los modelos sirven para acceder a la información, las Views almacenan la lógica y tratan la información de los modelos y las Templates se utilizan para mostrar la información al usuario. Los modelos se encuentran en el archivo models.py, las views en el archivo views.py y las templates en la carpeta templates.

Tal y como se ha mencionado anteriormente, la aplicación ha sido desarrollada mediante el framework de Django. El flujo de ejecución de las aplicaciones que hacen uso de este framework suele ser el siguiente:

1. El usuario realiza una petición HTTP a través de una url ubicada en el archivo urls.py 
2. Esta url está asociada a una vista (view), la cual se encarga de procesar la petición. Para ello, utiliza el modelo para leer/escribir datos  y después produce una respuesta HTTP, enviando los datos pertinentes a una template (view).
3. La plantilla recibe los datos de la vista y muestra el resultado producido por la vista.

### Componentes del sistema
El sistema Decide se divide en varios módulos, tal y como define Wadobo en este [documento]:(https://github.com/wadobo/decide/blob/master/doc/subsistemas.md)

* **Autenticación.** Módulo que permite iniciar sesión a los votantes a la hora de votar. 

* **Censo.** Módulo que registra las personas que pueden votar en una votación. 

* **Votaciones.** Este módulo se encarga de crear las votaciones y sus características.

* **Cabina de votación.** La cabina de votación muestra la interfaz para votar. 

* **Almacenamiento de votos cifrados.** El almacenamiento de votos se encarga de guardar los votos cifrados en una base de datos. 

* **Recuento / MixNet.** El módulo de MixNet también está bastante relacionado con el cifrado de votos. Tal y como menciona Wadobo, una mixnet es “una red de ordenadores que generarán una clave compartida para cifrar los votos”. Por tanto, un voto será descifrado para recuento cuando todos los componentes de la mixnet se pongan de acuerdo.

* **Post-procesado.** El post-procesado recoge los valores calculados por el módulo de recuento y los transforma en un resultado.

* **Visualizaciones de resultados.** Por último, el módulo de visualización se encarga de representar los resultados del post-procesado. 

A continuación se resume brevemente las relaciones entre los distintos módulos:

* El eje central del sistema decide es el módulo de votaciones. Todos los módulos dependen de él en algún aspecto.

* El módulo de autenticación está relacionado con cabina y censo, los cuales también están estrechamente relacionados con el módulo de votación. Se debe comprobar que la persona que va a votar mediante la cabina ha iniciado sesión en la aplicación y que, además, se encuentra censada en la votación correspondiente. 

* El módulo de cabina, a su vez, depende del módulo de almacenamiento. El almacenamiento, como se ha explicado previamente, guarda el resultado votado en la cabina de votación de manera cifrada. El módulo MixNet recoge los votos del almacenamiento y los descifra de manera que no se sepa las opciones que han votado las personas.  

* Por último, el post-procesado recoge los recuentos realizados sobre la votación pertinente y utiliza un método determinado para producir el resultado final. Gracias al post-procesado, el módulo de visualizer muestra los resultados de la votación de alguna manera (gráfica, tablas, estadísticas…).

El equipo egc-sierrezuela-3 se ha encargado de realizar incrementos funcionales sobre los módulos de **censo, votación y visualización,** tal y como se detalla en el siguiente apartado. 

### Incrementos funcionales

### Exportación de censo
La funcionalidad de exportación de censo permite guardar en un archivo csv los censos que el usuario desee. Para acceder a esta funcionalidad es imprescindible que el usuario tenga el rol de administrador. 

Esta función se encuentra accesible en  /admin/census/census. Una vez que el usuario administrador accede ahí, para utilizar esta funcionalidad deberá seleccionar los censos que desea exportar y acto seguido selecciona en el desplegable “actions” la funcionalidad de exportar censo. 

Tras realizar la acción de exportar censo, se descargará en el equipo del usuario un archivo denominado “censo.csv” con los censos seleccionados. El archivo presenta la información en estructura de columnas. La primera columna se denomina “Id votante” y la segunda columna se denomina “Id votación”. Las filas siguientes representan los pares id del votante e id de la votación que se seleccionaron en la lista de censos del panel de administración. 

### Importación de censo
Análogamente, se ha desarrollado una funcionalidad que consiste en la importación de censos. Esta funcionalidad, al igual que la anterior, se encuentra en el panel de administración de censos (admin/census/census) y es imprescindible que el usuario tenga el rol de administrador. 

El usuario administrador selecciona los censos que desea eliminar y a continuación elige los nuevos censos que quiere importar mediante la acción “Import census” del desplegable. Tras ello, el usuario será redirigido a una vista en la que deberá seleccionar el archivo de los censos que quiere importar en el formato indicado, teniendo en cuenta que no puede insertar censos que hagan referencias a votaciones o usuarios que no estén almacenados en la base de datos. 

Si todo va bien, al realizar la importación de censos, el usuario obtendrá un mensaje de éxito con los censos que se han importado. Por el contrario, si el usuario ha intentado importar un archivo con el formato erróneo o con datos incorrectos, será avisado.

### Validación de creación de censos
Como se ha mencionado en la funcionalidad anterior, la importación de censos requiere que los datos que se pretenden importar correspondan a votaciones y usuarios ya existentes en la base de datos. Para garantizar esto se ha realizado una validación del formulario de creación de censos que se encuentra en el panel de administrador. 

La validación de creación de censos se encarga de comprobar si los ids que hacen referencia a la votación y a los usuarios existen en la base de datos. Si ese es el caso, el censo se creará correctamente. Sin embargo, si se introducen ids que no se corresponden con votaciones o usuarios ya existentes, entonces el usuario administrador será avisado y no se creará el censo correspondiente. 

### Filtro de censos por edad o sexo
Otro incremento funcional que se ha realizado sobre el módulo de censos ha sido la implementación de filtros de edad o sexo.  De esta manera, un usuario administrador podrá filtrar los censos por votación (opción original del sistema Decide) por sexo “Hombre”, “Mujer” u “Otro” y por edad “18-30 años”, “31-50 años” y “+50 años”. Para este incremento funcional nuestro equipo se ha tenido que integrar con el equipo egc-sierrezuela-2, que se ha encargado de modificar el módulo de autenticación. Concretamente, entre otras tareas, realizó una modificación del modelo User de Django, añadiéndole una relación OneToOne a otra entidad denominada “Persona”, la cual posee los atributos edad, dirección ip, región y sexo. 

Esta funcionalidad, al igual que las anteriores, se encuentra en /admin/census/census, y para acceder a ella es fundamental que el usuario tenga roles de administrador. Una vez que acceda al panel de administración de censo deberá elegir el filtro que desea aplicar en el panel de la derecha, pudiendo combinar si lo desea varios filtros, como por ejemplo filtrar por votación y edad. 

### Elección de tipo de post-procesado en la votación

### Soporte para preguntas múltiples en votación

### Enlace personalizado para votar 

### Mostrar información en tiempo real en visualización de resultados 
Antes de realizar esta implementación, los únicos datos de una votación que se podían conocer eran los resultados obtenidos una vez que esta finalizara. La funcionalidad titulada como “visualización en tiempo real” permite conocer datos de las votaciones mientras se encuentran en progreso, por lo que saber cuántas personas están censadas en la votación e, incluso, cuantas han votado ya se vuelve algo fácil de conocer.

Para acceder a esta funcionalidad se debe iniciar una votación y dirigirse a /visualizer/id-votación. Dependiendo del estado de la votación que queremos visualizar, podremos ver tres posibilidades:

* Si la votación todavía no se ha iniciado mostrará el título de la votación y en el campo estado indicará que la votación no ha comenzado.

* Si la votación se encuentra en progreso se mostrará el estado, el número de personas censadas en esa votación, el porcentaje de participación y el número de votos totales.

* Si la votación está finalizada se indicará en el estado y se mostrarán los resultados obtenidos.



### Pintado de gráficas en visualización
Esta funcionalidad consiste en representar los datos en tiempo real para aquellas votaciones que se encuentran en progreso. Para realizar la representación se ha utilizado [Charts](https://www.chartjs.org/) y lo aprendido de esta [web](https://code.tutsplus.com/es/tutorials/getting-started-with-chartjs-line-and-bar-charts--cms-28384) 
En nuestro proyecto, esta funcionalidad es accesible desde el módulo visualizer y eligiendo la votación que se quiere mostrar: visualizer/id-votación.




## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
El proceso de desarrollo seguido 

## Entorno de desarrollo (800 palabras aproximadamente)
Para el desarrollo del proyecto todos los miembros del equipo han utilizado el sistema operativo Ubuntu 20.04. Todo el equipo ha optado por el uso de máquinas virtuales mediante VirtualBox salvo Lucía Torres Gómez, quien utiliza Ubuntu mediante un disco duro externo. 

Durante el desarrollo del proyecto se han utilizado las siguientes herramientas y tecnologías:

* **Git**. Git se ha utilizado como sistema de control de versiones. 
* **GitHub**. Esta herramienta se ha utilizado como repositorio de código. Con GitHub hemos realizado también la gestión de incidencias gracias al apartado "Projects", en el que se pueden crear diversos tableros. 
* **GitHub Actions**. Esta herramienta se ha empleado para crear el servidor de integración continua. 
* **Heroku**, para realizar el despliegue de la aplicación. 
* **Docker**, para desplegar la aplicación mediante contenedores y aislar las diferentes partes del sistema. 
* **Postgres**. Se ha utilizado como base de datos de la aplicación. 


El lenguaje de programación ha sido Python y se han utilizado los siguientes módulos en estas versiones:
* Django: 2.0
* pycryptodome: 3.6.6
* djangorestframework: 3.7.7
* django-cors-headers: 2.1.0
* requests: 2.18.4
* django-filter: 1.1.0
* psycopg2: 2.8.4
* django-rest-swagger: 2.2.0
* coverage: 4.5.2
* django-nose: 1.4.6
* jsonnet: 0.12.1                                                                                                                                                  
Además, se ha instalado la librería de selenium y el navegador web Chromium junto con el driver chromedriver para realizar pruebas de navegación.

Para desarrollar el código del proyecto todos los miembros del equipo han utilizado el IDE Visual Studio Code y la extensión de Python para poder ejecutar el código sin errores. 
A continuación se explica cómo se ha instalado el sistema Decide en los equipos de los miembros del grupo. 

### Instalación del sistema Decide

Lo primero que tenemos que hacer es crear un entorno virtual de Python mediante el comando `python3 -m venv <nombre>`. Para acceder al entorno virtual ejecutamos el comando `source <nombre>/bin/activate`

Creamos una carpeta y accedemos con la consola de comandos a ella
`mkdir proyecto`                                                                                                                                                                              
`cd proyecto`

Clonamos en local el proyecto y accedemos a él
`Git clone https://github.com/egc-sierrezuela-3/decide.git`                                                                                                            
`cd decide/decide`

Creamos un usuario decide y una base de datos para que guarden nuestra información:                                                                                    
`sudo su - postgres`                                                                                                                                              
`psql -c “create user decide with password ‘decide’”`                                                                                                                                             
`psql -c “create database decide owner decide”`                                                                                                                                             
`exit`                                                                                                                                             

instalamos el contenido del requirements.txt
`pip install -r requirements.txt`                                                                                                                                             

Para ejecutar el programa es necesario poseer un archivo local_setting.py localizado en decide/decide que contega:
```ALLOWED_HOSTS = ["*"]

MODULES = [
    'authentication',
    'base',
    'booth',
    'census',
    'mixnet',
    'postproc',
    'store',
    'visualizer',
    'voting',
]

BASEURL = 'http://localhost:8000'

APIS = {
    'authentication': BASEURL,
    'base': BASEURL,
    'booth': BASEURL,
    'census': BASEURL,
    'mixnet': BASEURL,
    'postproc': BASEURL,
    'store': BASEURL,
    'visualizer': BASEURL,
    'voting': BASEURL,
}


DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'decide',
        'USER': 'decide',
        'PASSWORD': 'decide',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
KEYBITS = 256
```

Creamos un usuario que tenga los permisos necesarios para poder modificar Decide. En nuestro caso lo llamaremos sierrezuela.                                   
`./manage.py createsuperuser  sierrezuela`

Migramos la base de datos                                                                                                                                         
`./manage.py makemigration`

`./manage.py migrate`                                                                                                                                             

Desplegamos la aplicación con la configuración estipulada en el `local_settings.py`:                                                                              
`./manage.py runserver`

Accedemos a la URL que muestra por consola y ya tendríamos nuestra aplicación desplegada en local.


 ## Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

 ## Conclusiones y trabajo futuro
El equipo egc-sierrezuela-3 se muestra satisfecho, de manera general, sobre el trabajo realizado y los resultados obtenidos. Nos gustaría destacar tanto el proceso de gestión de incidencias como el proceso de gestión del código fuente, ya que estos han sido claves para conseguir los objetivos propuestos. 

Por un lado, el uso de etiquetas y descripciones para las issues ha sido fundamental a la hora de organizar y clasificar el trabajo. Aunque el uso de etiquetas no pueda parecer útil, gracias a ello el equipo ha sabido distinguir y acotar muy bien el trabajo que había que realizar en cada tarea. Asimismo, redactar las descripciones de las tareas nos ha ayudado a conocer los detalles necesarios para que estas fueran realizadas con éxito. Nos gustaría destacar este aspecto ya que nuestro equipo ha trabajado en otros proyectos previamente en los que no se ha llevado a cabo un proceso de gestión de incidencias, por lo que surgían muchas contradicciones y conflictos a la hora de ejecutar las tareas.

Por otro lado, utilizar una rama por funcionalidad ha ayudado a los miembros del equipo a realizar el trabajo de manera ordenada. Además, al estar trabajando sobre una rama de una funcionalidad en concreta se favorece la realización de commits atómicos, por lo que se puede ver claramente en qué ha estado trabajando cada miembro del equipo y su aportación sobre el proyecto. 

Uno de los puntos negativos a destacar en la realización del proyecto ha sido la integración con los miembros de los otros equipos. La organización de los equipos se fundamentó en crear un repositorio de trabajo por cada equipo, y crear un repositorio padre en el que se han introducido los incrementos funcionales una vez que estos estuvieran finalizados. Llevar a cabo esta práctica ha provocado la aparición de muchos conflictos y problemas bastante complejos de solucionar. Quizá habría sido buena idea crear un repositorio padre y repositorios por cada integración a realizar. De esta manera, las integraciones se habrían realizado de manera continua, y no al final del proyecto, tal y como ha ocurrido en nuestro caso. 
Además, al ser la primera vez en la que varios equipos trabajan sobre un mismo proyecto, pensamos que se deberían haber realizado más reuniones para planificar la realización del trabajo y tener un mayor control sobre el estado del proyecto.


Debido a la falta de tiempo, nuestro equipo tenía ideas que finalmente no han sido posible llevar a cabo, lo que ha provocado que algunas funcionalidades no estén tan completas como nos gustaría. A continuación se describen algunas ideas para mejorar el sistema en el futuro:

* Rediseñar el modelo de censo. Actualmente, un censo es un par de dos ids, uno perteneciente a la votación y otro perteneciente al votante. Sería bastante interesante realizar una agrupación de censos, de manera que un censo estuviera formado por personas que cumplan una serie de características. Por ejemplo, un censo que agrupara a las personas de 18 a 25 años. 

* En relación con el punto anterior, se podría haber implementado una funcionalidad que permitiera reutilizar los censos desde la propia aplicación. Esto se puede realizar de manera indirecta con la funcionalidad de importación de censos, aunque para ello es necesario importar un archivo con un formato determinado que debe estar guardado en el equipo local. 

* En cuanto al módulo de visualizaciones, en un futuro se podrían añadir filtros que permitieran generar gráficos o tablas estadísticas de las votaciones según las características de los votantes. Por ejemplo, si la votación se ha realizado a personas de varias ciudades de España, se podría implementar una funcionalidad que permitiera ver el porcentaje de personas de cada ciudad que ha votado. Otro ejemplo podría ser el análisis estadístico de los resultados según el género de los votantes. 

Finalmente, como conclusión general, estamos satisfechos con la gestión interna realizada en nuestro equipo, aunque de cara al futuro será fundamental estudiar nuevas formas de trabajo en proyectos que impliquen la participación de un mayor número de personas, para así evitar (o al menos mitigar) los problemas anteriormente descritos.
