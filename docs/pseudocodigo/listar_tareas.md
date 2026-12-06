# Pseudocódigo: Listar Tareas

Este pseudocódigo permite listar las tareas que se encuentren previamente cargadas en la base de datos. Si existen registros, los recorre y muestra su información; de lo contrario, informa que no hay tareas disponibles.
´´´´
Algoritmo ListarTareas
			Definir totalTareas, i Como Entero
			Definir titulos, descripciones, estados Como Cadena
			
			// Tareas cargadas actualmente en la aplicación
			totalTareas <- 3
			Dimension titulos[3], descripciones[3], estados[3]
			
			titulos[1] <- "Estudiar para entrevista"
			descripciones[1] <- "Examen para empezar a estudiar ingles"
			estados[1] <- "completada"
			
			titulos[2] <- "Estudiar examen ISTQB"
			descripciones[2] <- "Se debe estudiar y realizar los simulacros."
			estados[2] <- "completada"
			
			titulos[3] <- "Realizar o ver cursos"
			descripciones[3] <- "Ver entrevistas para cuando se reciba una llamada."
			estados[3] <- "pendiente"
			
			// Validación de registros existentes
			Si totalTareas > 0 Entonces
				Escribir "=== LISTA DE TAREAS ==="
				Para i <- 1 Hasta totalTareas Hacer
					Escribir "ID: ", i
					Escribir "Título: ", titulos[i]
					Escribir "Descripción: ", descripciones[i]
					Escribir "Estado: ", estados[i]
					Escribir "-----------------------"
				FinPara
			SiNo
				Escribir "No hay tareas registradas en la base de datos."
			FinSi
FinAlgoritmo

