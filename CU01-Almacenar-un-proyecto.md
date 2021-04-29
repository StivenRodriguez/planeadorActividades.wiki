### Identificación
| Campo | Información |
| ------------- | ------------- |
| Autor  | Stiven Rodriguez - 24/04/2021  |
| Nombre  | Almacenar un proyecto  |
| Descripción  | Persistir la información de nombre del proyecto, persona encargada del proyecto, fecha de inicio del proyecto, descripción general del proyecto. En dicha ventana también deben de haber dos botones, uno para guardar la información digitada por el usuario y otro para salir de esta ventana en caso de que se haya elegido esta opción erróneamente.  |
| Datos de entrada  | nombre del proyecto, persona encargada del proyecto, fecha de inicio del proyecto, descripción general del proyecto  |
| Datos de salida  | N/A  |
| Actor  | Usuario  |
| Requerimiento base  | RQ01  |
| Precondiciones  | Cargar recursos previamente  |
| Postcondiciones  | Regresar a la pantalla de inicio  |
| Mockup  |  ![Captura de Pantalla 2021-04-27 a la(s) 5 52 27 p  m](https://user-images.githubusercontent.com/52792235/116618197-5a9af480-a904-11eb-85c4-abe69507d8f3.png)|

### Flujo
| Actor | Sistema |
| ------------- | ------------- |
| 1. Registrar los datos entrada  | Contenido de la celda  |
| 2. Hacer click sobre el botón "Guardar"  | 3. Validar que los campos de entrada no estén vacíos  |
|   | 4. Validar que las fechas sean mayores que a hoy  |
|   | 5. Persistir la información, y devolver un mensaje de éxito.  |
|   | 6. Mostrar en pantalla el mensaje de éxito.  |
| 7. Hacer click sobre el botón "Salir"  | 8. Mostrar en pantalla mensaje de confirmación de salida |
|   | 9. salir |


### Excepciones
| Paso | Solución |
| ------------- | ------------- |
| 3. Los campos no son vacíos  | 3.1 No almaceno  |
|  | 3.2 Mensaje de pantalla "Datos vacíos"  |
|  | 3.3 Volver a la pantalla de almacenar  |