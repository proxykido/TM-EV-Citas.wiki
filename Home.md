Welcome to the TM-EV-Citas wiki!

El software esta diseñado de 3 clases que son los "objetos" con los que se estará trabajando, tal y como se especificó en la actividad.

La principal clase, el cual es la base, es EV, sin embargo esta actividad se compone de los componentes **Doctores**, **Pacientes** y **Citas**.

Estas clases manejan meramente el control de la instancia y sus propiedades, que son los datos básicos de esos objetos.

La clase main se encarga de crear y guardar las instancias usando ArrayList de cada uno de los tipos de clases, muestra un menú interactivo para realizar las diferentes actividades.

En cuanto se inicia el programa se le solicita al usuario las credenciales básicas para poder usar el sistema, las cuales estan hard-coded en el código.
El usuario y contraseña del sistema son **admin** | **admin**

Enseguida se muestra el menú de opciones las cuales son:
1. Alta doctores: Registrar un doctor y su especialidad
2. Alta pacientes: Registrar un paciente
3. Agendar cita: Crear una nueva cita con datos básicos (Fecha/hora y motivo de la cita)
4. Mostrar citas: Muestra todas las citas actualmente generadas y almacenadas
5. Relacionar citas: Muestra las citas disponibles actualmente, y solicita la cita a modificar, en seguida se muestra los doctores y pacientes solicitando sus IDs. Al ingresarlos se reemplaza la cita con los nuevos datos.
0. Salir: Termina el programa