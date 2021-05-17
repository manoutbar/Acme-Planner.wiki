Reorganizar features
```
Feature ->
	conjunto de requisitos funcionales:
		anonymous - shout - crear
		anonymous - shout - listar

Feature ->
		manager - task - listar
		manager - task - listar propias
		manager - task - crear
		manager - task - actualizar
		manager - task - eliminar

Feature ->
		manager - worplan - listar
		manager - worplan - crear
		manager - worplan - actualizar
		manager - worplan - borrar
		manager - worplan - propuesta de periodo de ejecución
```

Presupuesto OK

```
Lint -> preparar para la próxima

Modelo de datos -> 

	Dashboard -> Double en lugar double

	Sugerencia: faltan algunas restricciones, por ejemplo el periodo de ejecución tiene un comienzo y un final, incluir restricciones a nivel de servicio (cuadrado azul)

	NOTA: falta campo published
```
```
Revisión aplicación
	- METER 6 SHOUTS EN SAMPLE-DATA
	- FALTA 1 TAREA EN EL LISTADO PUBLICO DE TAREAS (COMO ANONIMO)

	- LISTADO DE PLANES DE TRABAJO:
		- testing de listados a bajo nivel

	- traducir literal become a manager

	TAREAS
	- incluir comprobación:
		entre las fechas de inicio y fin del periodo de ejecucion no puede haber menos tiempo que horas de trabajo se cargan en la tarea

	PLAN DE TRABAJO
	- Descripción: textarea
	- Incluir tareas al plan de trabajo
```