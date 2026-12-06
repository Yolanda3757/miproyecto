# Pseudocódigo: Crear Tarea

Este módulo recibe los datos ingresados por el usuario, valida que la información obligatoria esté completa y registra la nueva tarea en la base de datos con el estado inicial `"pendiente"`.

```text
Algoritmo CrearTarea
	Definir titulo, descripcion, estado Como Cadena
	
	Escribir "Ingrese el título de la tarea:"
	Leer titulo
	
	// Validación de campo obligatorio
	Si titulo <> "" Entonces
		Escribir "Ingrese la descripción de la tarea (opcional):"
		Leer descripcion
		
		// Estado inicial por defecto
		estado <- "pendiente"
		
		// Simulación de persistencia en base de datos
		Escribir "Guardando tarea en base de datos..."
		Escribir "Título: ", titulo
		Escribir "Descripción: ", descripcion
		Escribir "Tarea creada exitosamente con estado: ", estado
	SiNo
		Escribir "Error: El título de la tarea no puede estar vacío."
	FinSi
FinAlgoritmo
