Notas del "project follow up"

Especificar todos los roles para cada uno porque según el rol.

- Revisar estrategia de desarrollo de las tareas

- Incluir tareas de gestión

- Incluir tareas según la metodología explicada

- Para la factura incluir amortización para software y hardware (amortizarlo de forma lineal)
	(precio equipo total / años * horas en año)

- Limpiar el modelo de datos

- Revisar modelo de la entidad SPAM

- Implementar modelo de configuración
	- SPAM_WORDS
	- THRESHOLD
	- TIPO MONEDA PERMITIDO

- Entidad task
	-> eliminar parámetro de restricción Future

- SHOUTS:

	- anónimo 
		-> restricción length autor +5 caracteres

		Listado: Si no hay vista de detalle en la URL hay que incluir campo URL

- MANAGER:
	
	-> Listado de tareas del usuario autenticado

	-> No está el acceso directo al manager

	-> Implementar usuario manager

Welcome to the Acme-Planner wiki!


***

Roles:

Manager: 
- Planifica
- Crea tareas
- Supervisa el seguimiento
- Replanifica
- Instancia el proyecto

Analista:
- Obtiene los requisitos del enunciado
- Crea los modelos de dominio
- Define los *features*

Tester:
- Prueba la funcionalidad
- Prueba el rendimiento
- Realiza las pruebas de aceptación


