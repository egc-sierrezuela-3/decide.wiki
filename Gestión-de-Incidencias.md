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
* Module ideas: Posibles tareas a realizar en el proyecto.
* To do: Tareas que se van a realizar pero aún no se han iniciado.
* In progress: La tarea está siendo realizada.
* In review: La tarea debe ser revisada por un miembro distinto al que la ha realizado.
* Done: La tarea ha sido completada.

Cada issue será asignada a uno o más miembros para su realización y cada miembro será responsable de sus
tareas.