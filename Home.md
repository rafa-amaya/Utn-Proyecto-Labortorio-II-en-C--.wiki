**Descripción detallada (alcance)**
El programa contara con un menu y submenues que permitiran, de formar oredanda y de facil acceso, gestionar el alta, baja, modificacion y listados declientes, articulos, presupuestos, proveedores con los cuales se podran realizar un balance diario.Cada Una de estas entidades tendra un codigo de identificacion que la representara en su respectivo archivo. 
El objetivo a alcanzar con este progrma es poder controlar los ingresos e egresos tanto de las reparaciones como de las ventas (accesorios y repuestos) de celulares manejando su respectivo stock. No permitira realizar ventas de accesorio o repuestos que no tengan stock .

Se intentara manejar :
* inicio de sesion con usuario contraseña y su correspondiente caja diaria
	1. Usurio Registrado
Usuario : angel
Contraseña: angel
	2. Alta a usuarios nuevos dentro de "OPCIONES USUARIO"
CLAVE EMPRESARIAL: afk
* Presupuesto con validacion de fecha 
* calendario con eventos correspondientes al dia 
* una interfaz gráfica amigable con el usuario
* ventanas emergentes (fallo en el ingreso)
* elección de las opciones de ingreso por teclado direccional
* incorporar SDL para la pantalla de precentacion y cierre 

El sistema contara con las siguientes salidas:

* Ventas:
Al realizar una venta se preguntara si se desea cargar un presupuesto realizado previamente, en el caso que se cargue un presupuesto los artículos correspondientes serán cargados como artículos de la venta, también se podrá cargar nuevos artículos a la misma venta.  Al finalizar la venta se guarda en  un archivo de venta los datos del cliente, el importe y el número de venta que estará relacionado con un archivo de artículos correspondientes a la misma venta. 
Cualquier producto que no tenga stock no se permitirá incluirlo a la venta.

* Listados:
Clientes
Articulos
Ventas
Presupuestos
Proveedores

* Informes:
Cliente con más compras.
Articulo más vendido.
Usuario con más ventas.
Venta total del mes y ganancia.
Gastos a proveedores.

![](https://photos.app.goo.gl/uatMEqLR7wFjG4wu5)


