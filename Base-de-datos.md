# Base de datos utilizada

La aplicación se sirve de una base de datos SQLite para mostrar información y generar informes a partir de la misma. Dicha base de datos está compuesta por una única tabla, cuyos campos son los siguientes:

![Diagrama BBDD](https://raw.githubusercontent.com/amogalla/DI-Practica_5/main/tabla.png)

* El campo **id** es la clave primaria de la tabla y será autogenerada por el programa al añadir un nuevo alumno.
* En **curso** almacenamos la clase a la que pertenece un alumno. Por ejemplo, "1º ESO", "2º Bach", etc.
* Los atributos **suspensos1**, **suspensos2**, **suspensos3** son números enteros que indican el número de asignaturas suspensas por el alumno al final de cada evaluación.
* En **itinerario** se almacena si el alumno está matriculado en "Ciencias Sociales", en "Humanidades", o cualquiera de los diferentes itinerarios posibles.
* **Optativa** representa la asignatura optativa elegida por el alumno en dicho curso.
* Por último, el campo **repetidor** indica si el alumno está repitiendo en el año en curso. Este dato puede ser importante a la hora de extraer informes.