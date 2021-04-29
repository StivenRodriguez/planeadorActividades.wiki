### Identificación
| Campo | Información |
| ------------- | ------------- |
| Autor  | Stiven Rodriguez - 24/04/2021  |
| Nombre  | Almacenar recursos  |
| Descripción  | Persistir la información de nombre completo, un cargo y un correo electrónico.  |
| Datos de entrada  | nombre completo, cargo y correo electrónico  |
| Datos de salida  | N/A  |
| Actor  | Usuario  |
| Requerimiento base  | RQ01  |
| Precondiciones  | N/A  |
| Postcondiciones  | Regresar a la pantalla de inicio  |
| Mockup  |![Dem1](https://user-images.githubusercontent.com/52792235/116618741-13613380-a905-11eb-8463-51d353e0fb01.png)|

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