Vista Principal (Pantalla de Inicio de Sesión)
En esta pantalla, el usuario debe ingresar su usuario y contraseña para acceder a la aplicación. Una vez que el usuario proporciona estos datos, el sistema debe verificar sus credenciales (autenticación).
  *Usuario
  *Contraseña
  *Botón de Iniciar Sesión

Autenticación del Usuario.
Cuando el usuario hace clic en Iniciar Sesión, el sistema verifica si las credenciales son correctas. Dependiendo del tipo de usuario (vendedor o cliente), el sistema lo redirige a la vista correspondiente.

Vista del Vendedor:
-Muestra un listado de Clientes: Cada cliente con siguientes atributos:
*Id Usuario
*Nombre del Cliente
*telefono
*Contraseña
*Comentarios
*Monto Pagado
*Monto Pendiente
*Accion

-Gestión:
*Boton para Crear nuevo cliente: Un formulario para agregar un nuevo cliente con los datos necesarios.
*Boton para Modificar cliente: Opción para editar los detalles de un cliente existente.
*Boton para Eliminar cliente: Opción para eliminar un cliente de la lista.
*Boton para para agregar pago.

-Cliente: Vista de Compras y Pagos
Si el usuario es un cliente, la vista mostrará una lista de compras que ha realizado con la información relacionada pagos.

Vista del Cliente:
*Listado de Compras: Muestra las compras realizadas por el cliente, con detalles como el id producto, la cantidad, el precio y la fecha de compra.
*Listado de Pagos:
*Pagos realizados (fecha, monto, etc.).
*Monto pendiente de pago (si lo hay).
*Crear Nuevo Pedido: Opción para realizar un nuevo pedido, seleccionando los productos y cantidades deseadas.
*Ver compras anteriores.
*Ver pagos realizados y los pendientes.
*Realizar nuevos pedidos.