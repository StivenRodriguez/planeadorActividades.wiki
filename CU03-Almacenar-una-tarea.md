### Identificación
| Campo | Información |
| ------------- | ------------- |
| Autor  | Stiven Rodriguez - 24/04/2021  |
| Nombre  | Almacenar una tarea  |
| Descripción  | Persistir la información al crear una tarea asociada a una actividad. El responsable se debe seleccionar de los recursos cargados previamente al momento de haber sido creado el proyecto.  |
| Datos de entrada  |  Nombre, fecha inicio, duración, Responsable y descripción de la tarea.  |
| Datos de salida  | N/A  |
| Actor  | Usuario  |
| Requerimiento base  | RQ04  |
| Precondiciones  | Cargar una actividad previamente  |
| Postcondiciones  | Regresar a la pantalla de actividad  |
| Mockup  |  ![Dem3](https://user-images.githubusercontent.com/52792235/116622497-67224b80-a90a-11eb-8b1a-a74ee8283a2e.png) |

### Flujo
| Actor | Sistema |
| ------------- | ------------- |
| 1. Registrar los datos entrada  | Contenido de la celda  |
| 2. Hacer click sobre el botón "Guardar"  | 3. Validar que los campos de entrada no estén vacíos  |
|   | 4. Persistir la información, y devolver un mensaje de éxito.  |
|   | 5. Mostrar en pantalla el mensaje de éxito.  |
| 6. Hacer click sobre el botón "Salir"  | 7. Mostrar en pantalla mensaje de confirmación de salida |
|   | 8. salir |

### Excepciones
| Paso | Solución |
| ------------- | ------------- |
| 3. Los campos no son vacíos  | 3.1 No almaceno  |
|  | 3.2 Mensaje de pantalla "Datos vacíos"  |
|  | 3.3 Volver a la pantalla de almacenar  |