La gestión del código fuente del equipo egc-sierrezuela-3 se llevará a cabo mediante el sistema de control de versiones Git. El repositorio de código del equipo se encuentra en GitHub y se encuentra disponible en [este enlace.](https://github.com/egc-sierrezuela-3/decide)
En este documento se detalla los tipos de ramas que se utilizan en el proyecto, así como la política de nombrado, las operaciones sobre las ramas y, por último, varios escenarios prácticos.

## Tipos de ramas 
En nuestro proyecto se han utilizado los siguientes tipos de ramas:

* **Rama master.** La rama master representa la rama principal que contiene la versión actual y estable del proyecto. 

* **Rama develop.** La rama develop es similar a master aunque, como se verá en la sección _Operaciones sobre ramas_, es una rama que recibirá las actualizaciones de las otras ramas. La rama develop, al igual que la rama master, contiene la versión actual y estable del proyecto. 

* **Rama feature.** Las ramas de tipo feature se utilizan para desarrollar las distintas funcionalidades del proyecto, así como las propuestas de cambio y tareas como despliegue en docker, heroku, etc. Las propuestas de cambio se pueden dar debido a fallos encontrados o ajustes de funcionalidades. Por cada tarea que implique desarrollar una funcionalidad o realizar una propuesta de cambio existirá una rama de tipo feature.

* **Rama test.** Las ramas de tipo test se utilizan para realizar pruebas sobre las funcionalidades desarrolladas. Por cada funcionalidad desarrollada existirá una rama de tipo test. 

## Nombrado de ramas 

Según las definiciones del apartado anterior, en el proyecto coexisten ramas del mismo tipo. Es por ello que se ha acordado utilizar una nomenclatura para diferenciarlas. La nomenclatura es del tipo `tiporama/project-id`, donde:

* **tiporama** puede poseer los valores feature o test, dependiendo de si la rama se utilizará para desarrollar un incremento funcional o pruebas. 
* **project** puede poseer los valores de los nombres de los tableros creados en el apartado Projects de GitHub. En nuestro caso, tenemos 3 tableros cuyos nombres coinciden con los nombres de los módulos de Decide que nuestro equipo ha modificado. 
* **id** se corresponde con el id de la issue que GitHub asigna automáticamente cuando esta es creada. 

**Ejemplo.** Imaginemos que creamos una una issue en el tablero **censo** que consiste en **añadir una nueva funcionalidad** al módulo censo. Una vez que creamos la funcionalidad, GitHub le asigna el identificador **28**. Por tanto, el nombre de la rama será feature/censo-28

Para las ramas de tipo feature que consistan, por ejemplo, en realizar tareas de despliegue, se seguirá la siguiente nomenclatura: `feature/nombredescriptivo-id`, donde **nombredescriptivo** es un nombre que describa para qué se va a utilizar esa rama. Por ejemplo, si vamos a desplegar la aplicación en Heroku y el id de la issue es 9, nuestra rama se podría llamar feature/heroku-9 o feature/despliegueheroku-9. 


## Operaciones sobre ramas  

El equipo ha establecido las siguientes reglas cuando se realizan operaciones relacionadas con las ramas del proyecto:

* Todas las nuevas ramas del proyecto se crean a partir de la rama develop, ya que esta es la rama que posee el contenido más actualizado.
 
* No se podrá mergear el contenido de ramas de tipo feature o test a master directamente. Solo se podrá realizar merge de develop a master siempre y cuando el equipo considere que el proyecto ha alcanzado una versión funcional estable. 

* Una persona realizará push de sus ramas de tipo feature o tipo test cuando considere que ha terminado de realizar el trabajo de su tarea. 

* Para volcar el contenido de las ramas feature o test a develop, la persona creará una pull request donde asignará, como mínimo, a un revisor. Este revisor será el responsable de aprobar o denegar los cambios. Si los aprueba, el propio revisor realizará el merge hacia develop. 

* Para volcar el contenido de la rama master del proyecto a una rama del repositorio padre se seguirá el procedimiento explicado en el anterior punto. Bajo ningún concepto se puede realizar merge de un máster a otro. 

## Proceso de gestión del código fuente 
En este apartado se describe el proceso **completo** de gestión de código fuente, analizando para ello varias casuísticas:

### Casuística 1. Merge de una rama de tipo feature/test a develop

1. Crear la rama de tipo feature o test a partir de develop y siguiendo a la nomenclatura de nombrado acordada.
2. Añadir los commits necesarios siguiendo el formato de la plantilla del equipo. 
3. Realizar la operación push para subir la rama con los nuevos cambios. 
4. Crear una pull request en dirección a develop que describa los cambios realizados. 
5. Asignar la pull request a un revisor. 
6. El revisor aprueba o deniega la pull request y realiza un comentario. Si acepta, seguir a paso 7. Si deniega, volver a paso 3. 
7. Se realiza merge y se vuelcan los cambios a develop.

### Casuística 2. Merge de develop a master
Suponiendo que la rama develop está creada y actualizada:
1. Crear una pull request en dirección a master que describa el contenido que se desea introducir.
2. Asignar la pull request a un revisor.
3. El revisor aprueba o deniega la pull request y realiza un comentario. Si acepta, seguir a paso 4. Si deniega, añadir los commits necesarios y repetir el paso.
4. Se realiza merge y se vuelcan los cambios a master.

### Casuística 3. Merge de master del repositorio hijo a rama del repositorio padre para realizar integración.
1. Crear, en el repositorio padre, una rama a partir de develop con la nomenclatura acordada entre los grupos que van a integrar. 
2. Crear una pull request en dirección a la rama anterior que describa el contenido que se desea introducir.
Asignar la pull request a un revisor.
3. El revisor aprueba o deniega la pull request y realiza un comentario. Si acepta, seguir a paso 4. Si deniega, realizar los pasos explicados en las casuísticas 1 y 2.
4. Se realiza merge y se vuelcan los cambios a la rama de integración.