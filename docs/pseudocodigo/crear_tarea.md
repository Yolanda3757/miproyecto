# Pseudocódigo: Crear Tarea

Este módulo recibe los datos ingresados por el usuario, valida que la información obligatoria esté completa y registra la nueva tarea en la base de datos con el estado inicial `"pendiente"`.

```text
SubProceso CrearTarea()
    Definir titulo, descripcion, estado Como Cadena

    Escribir "Ingrese el título de la tarea:"
    Leer titulo

    // Validación de campo obligatorio
    Si titulo == "" Entonces
        Escribir "Error: El título de la tarea no puede estar vacío."
        Retornar
    FinSi

    Escribir "Ingrese la descripción de la tarea (opcional):"
    Leer descripcion

    // Estado inicial por defecto
    estado <- "pendiente"

    // Persistencia en base de datos
    GuardarEnBaseDeDatos(titulo, descripcion, estado)

    Escribir "Tarea creada exitosamente con estado: ", estado
FinSubProceso
