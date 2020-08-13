### Observer 

El patrón de diseño observer permite la relación de varios objetos, este prinicpio lo utilizamos en la parte de la clase status por la relación que tienen conectadas con RequestAdmin y las demás clases, Status es la clase "observer" que está a la espera de alguna actualización en el server.

### Facade

El uso del Facade como patron de diseño se centra en esconder la conplejidad al usuario, en este caso el servidor, este se encarga de recibir y hacer solicitudes a RequestAdmin, de tal modo que la complejidad del proceso de cada una de las clases no es algo por lo cual preocuparse.

