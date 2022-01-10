En el siguiente documento se define el proceso de gestión de incidencias que se va a realizar durante el proyecto.

# Plantilla de Issue
La **creación de cada Issue** conllevará los siguientes pasos:
1. Título de la issue: Definición concisa y clara de la tarea a realizar.
2. Descripción de la issue: Explicación completa de en qué consiste la tarea a realizar. En el caso en el que la issue sea sobre un fallo, la descripción debe contener qué problema se produce, los pasos que permiten reproducir dicho problema y datos adicionales como información sobre el despliegue del sistema, fotos con traza de errores...
3. Labels: Etiquetar correctamente la issue según las etiquetas definidas por el equipo.

# Etiquetas disponibles para las issues
Se han creado 4 tipos de etiqueta según el tipo, origen, prioridad y localización de la tarea.

## Tipo : Indica en qué consiste la tarea a realizar

* Functionality: La tarea implica la creación o mejora de una funcionalidad. La issue será cerrada cuando el sistema cuente con la nueva funcionalidad o mejora.

* Bug: La tarea consiste en arreglar un bug detectado en el sistema. La issue será cerrada cuando el error haya sido resuelto.

* Documentation: La tarea consiste en redactar un documento útil para el proyecto. La issue será cerrada cuando el documento ha sido revisado por un integrante distinto al que ha realizado la tarea.

* Test: La tarea consiste en realizar una prueba para una implementación concreta. La issue será cerrada cuando el test haya sido revisado y aprobado por el integrante asignado a la revisión.


## Origen: Indica de donde proviene la tarea

* Internal: La tarea a realizar pertenece al equipo de este repositorio.

* External: La tarea a realizar proviene de la necesidad de completar una funcionalidad desarrollada
parcialmente por otro equipo con el que nos integramos.
	
## Prioridad: Indica la urgencia con la que debe realizarse la tarea

* Urgent: La tarea debe realizarse con máxima brevedad posible. La tarea posee dependencias o tiene
un gran impacto en el proyecto.

* Medium: La tarea debe realizarse próximamente.

* Low: La tarea debe realizarse en algún momento del proyecto pero si no se realizase probablemente no 
	tendría impacto negativo.
	
## Localización: Indica en qué parte del proyecto se va a trabajar para realizar la tarea

* Frontend: La tarea afecta a la visualización del sistema.

* Backend: La tarea afecta al código interno del sistema.
	
## Etiqueta extra: 

* Help wanted: Una issue será etiquetada con esta label si el miembro asignado originalmente no consigue avanzar en la tarea y necesita ayuda de otro miembro.

# Estado de Issues

El estado de las issues irá siendo modificado en el projects. Columnas disponibles:
* Module ideas: Posibles tareas a realizar en el proyecto. Se tratan de ideas no vinculantes, es decir, ideas que no son obligatorias de realizar. 
* To do: Tareas que se deben realizar pero aún no se han iniciado.
* In progress: La tarea está siendo realizada.
* In review: La tarea debe ser revisada por un miembro distinto al que la ha realizado.
* Done: La tarea ha sido completada.

# Escenario práctico de gestión de incidencias 
Supongamos que un miembro del equipo ha tenido una idea sobre un nuevo incremento funcional, aunque no sabe si se podrá desarrollar por falta de tiempo, por lo que decide crear una issue en la columna `Module Ideas`, asignándole un título, descripción y una serie de etiquetas, tal y como se ha descrito anteriormente. 

Unos días después, el equipo decide abordar dicha tarea. En ese momento, se debe pasar la tarjeta a la columna `To Do`, y debe ser asignada a un miembro del equipo. No necesariamente debe ser asignada al creador de la tarea, ni esta persona debe ser obligatoriamente quien asigne la tarea a otra persona. Imaginemos que el miembro del equipo Raúl decide abordar esa tarea, aunque aún no la quiere empezar, por lo que en ese caso se asigna la tarea pero la deja la tarea en la columna `To Do`. 

En un momento determinado, Raúl decide trabajar en esa tarea. Por ello, la mueve a la columna `In Progress`. Cuando termine esa tarea, al ser un incremento funcional, crea una pull request y la asigna a un revisor. En ese momento, mueve la tarea a la columna `Review`. Una vez que el revisor aprueba el trabajo realizado, él o Raúl se encargará de mover la tarjeta a la columna `"Done"`, y la cerrará, dando por finalizado el trabajo. Aunque el trabajo sea denegado, la tarjeta seguirá en la columna `Review`, y el revisor deberá estar pendiente de las modificaciones realizadas, para así valorar de nuevo si la tarea finaliza o no. 

Se puede dar el caso en el que Raúl necesite ayuda en su tarea debido a que esta sea muy compleja o larga. En ese caso, añadirá la etiqueta "help wanted" a la tarjeta, y una o más personas se asignarán a la tarea. 