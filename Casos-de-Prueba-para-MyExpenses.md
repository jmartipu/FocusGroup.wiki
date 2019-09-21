| Caso de prueba  | Crear una nueva transacción ingresando o seleccionando todos los campos del formulario|
| ------------- | ------------- |
| **Código de la prueba**  | CP_MyExpenses_01  |
| **Propósito**  | Validar la creación de una nueva transacción ingresando o seleccionando todos los campos del formulario |
| **Resultados esperados**  | Que aparezca la transacción creada |
| **Recursos requeridos**  | 1 ingeniero de prueba con máquina virtual|
|**Pasos**|<br>1. Pulsar en el símbolo mas (+)<br/>2. Seleccionar la Cuenta <br/>3. Ingresar valor de Importe <br/>4. Seleccionar la Fecha/Hora <br/>5. Ingresar acreedor <br/>6. Seleccionar categoría, sí no hay categoría clic en el símbolo de mas<br/>7. Ingresar la nueva categoría <br/>8. Seleccionar un icono <br/>9. Hacer clic en aceptar <br/>10. Ingresar Notas <br/>11. Seleccionar proyección <br/>12. Seleccionar icono de chulo|

| Caso de prueba  | Crear una nueva cuenta ingresando o seleccionando todos los campos del formulario|
| ------------- | ------------- |
| **Código de la prueba**  | CP_MyExpenses_02  |
| **Propósito**  | Validar la creación de una nueva cuenta ingresando o seleccionando todos los campos del formulario |
| **Resultados esperados**  | Que aparezca la cuenta creada |
| **Recursos requeridos**  | 1 ingeniero de prueba con máquina virtual|
|**Pasos**|<br>1. Pulsar en el icono de tres líneas horizontales, icono ubicado en la parte superior izquierda del dispositivo<br/>2. Pulsar en el icono de flecha hacía abajo <br/>3. La aplicación despliega cuatro opciones: Nueva cuenta, Agrupamiento, Ordenar por y Ayuda <br/>4. Pulsar la opción nueva cuenta <br/>5. La aplicación muestra un formulario llamado Nueva cuenta <br/>6. Ingresar valor en el campo etiqueta <br/>7. Pulsar e ingresar valor en el campo Descripción <br/>8. Pulsar e ingresar valor numérico en el campo Balance inicial <br/>9. Pulsar campo de Moneda <br/>10. La aplicación despliega un listado de monedas <br/>11. Pulsar sobre moneda peso colombiano <br/>12. Pulsar sobre el campo de tipo 13. La aplicación despliega un listado de tipos <br/> |



| Caso de prueba  | Nueva categoría|
| ------------- | ------------- |
| **Código de la prueba**  | CP_MyExpenses_03  |
| **Propósito**  | Validar la creación de una nueva categoría sin icono|
| **Resultados esperados**  | Que al crear una transacción se permita seleccionar la categoría creada |
| **Recursos requeridos**  | 1 ingeniero de prueba con máquina virtual|
|**Pasos**|<br>1. Desde el formulario de nueva transacción el campo de categoría pulsar seleccionar <br/>2. Pulsar el símbolo mas (+)<br/>3. Ingresar valor de categoría <br/>4. Pulsar añadir <br/>5. Se debe ver la categoría que se creó <br/>6. Seleccionar categoría creada <br/>7. Pulsar flecha que indica regresar <-- <br/> |




| Caso de prueba  | Descartar la creación de transacción|
| ------------- | ------------- |
| **Código de la prueba**  | CP_MyExpenses_04  |
| **Propósito**  | Validar que aparezca el mensaje que confirme la acción de descarta la creación de transacción |
| **Resultados esperados**  | Mensaje de confirmación de acción de descartar transacción |
| **Recursos requeridos**  | 1 ingeniero de prueba con máquina virtual|
|**Pasos**|<br>1. Desde el formulario de creación de transacción  pulsar el símbolo X <br/>2. La aplicación genera mensaje 
 ¿Descartar nueva transacción? con botones sí y no <br/>3. Pulsar botón de sí<br/> 4. La aplicación retorna a la página principal donde se muestran las transacciones de la cuenta.|



| Caso de prueba  | Consultar transacción|
| ------------- | ------------- |
| **Código de la prueba**  | CP_MyExpenses_05  |
| **Propósito**  | Validar la generación de ventana emergente con la información de la transacción seleccionada |
| **Resultados esperados**  | Que aparezca la información de la transacción seleccionada en ventana emergente |
| **Recursos requeridos**  | 1 ingeniero de prueba con máquina virtual|
|**Pasos**|<br>1. Se mantiene pulsada la transacción a consultar<br/>2. La aplicación muestra ventana emergente con la información relacionada de la transacción seleccionada con opciones de selección Aceptar y Modificar <br/>3. Se pulsa la opción de Aceptar <br/>4. La aplicación retorna a la pantalla principal donde se listan todas las transacciones <br/>|
