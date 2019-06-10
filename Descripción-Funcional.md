# Glosario
* **App:** Esta aplicación desktop
* **Bloque:** Bloque de goma espuma 
* **Trabajo:** Es el detalle de las placas que hay que generar, este está compuesto por numero de placas a realizar, su altura y una descripción, por ejemplo para que cliente es.
* **Maquina:** Sistema embebido, la cortadora y su software.


# Funcionalidad Básica
El sistema va a organizar los diferentes Trabajos que se van a ir programando para que la Maquina los tome.
Cuando la Maquina pida un Trabajo por (por usb) esta va a buscar en una lista ordenada el primer Trabajo que cumpla con la altura del bloque (y la cantidad), y lo entrega a la Maquina (por usb) cambiando el estado del Trabajo.

Una vez procesado el Trabajo, la Maquina informa que finalizó, entonces la App descuenta la cantidad de placas obtenidas del trabajo, si llega a cero, se quita el trabajo de la lista. Si en cambio es un valor negativo porque se hicieron mas placas, se agrega un registro de stock.

## Carga de Trabajos
Se pueden cargar Trabajos en forma manual o en forma batch

### Carga manual
1. Se presiona el botón para agregar Trabajo
2. Se muestra el formulario en el que se va a poder ingresar:
    * La altura de cada placa.
    * La cantidad de placas deseadas
    * Fecha de entrega, para ordenar los Trabajos
    * El estado inicial (opcional). **Nota:** El estado podrá ser "ingresado" o "listo" (por defecto ingresado)
    * Prioridad (opcional). Si se le quiere dar prioridad a este trabajo mas allá de la fecha de entrega.
3. Al guardar el Trabajo se agrega en la lista, en el estado ingresado o listo.

### Carga Batch (por archivo csv)
1. Se presiona el botón para la carga batch
2. Se ingresa el archivo csv
3. La App carga los trabajos cargados en el archivo csv dejándolos en el estado establecido o en su defecto "ingresado"
4. Si hubo errores se debe continuar la carga y al finalizar se debe informar los errores y el numero de linea del csv que ocasionó el error.

## Estados del los Trabajos
* **Ingresado:** Se cargó el Trabajo, pero no es elegible para procesar.
* **Listo:** Se cargó el Trabajo y puede ser elegido para procesar.
* **Terminado:** El Trabajo ya se realizó (no aparecen en la lista).
* **Cancelado:** Se canceló el Trabajo (no aparecen en la lista).

## Atributos de los Trabajo 
* **Id:** Identifica univocamente un Trabajo
* **Altura:** Altura de las placas en milimetros
* **Cantidad:**  Cantidad de placas
* **Estado:** Estado del Trabajo
* **Descripción:** (Opcional) para que se pueda buscar un campo especifico.
* **Cantidad faltante*:** Cantidad de placas que faltan cortar

*Por ejemplo, si el trabajo requiere 1000 placas de 1cm y la maquina tiene cargados 4 bloques de 1 metro, la maquina va a cortar solo 400 placas, el resto es la cantidad faltante.

## Acciones sobre los Trabajos
* **Mover:** Se puede cambiar la posición del trabajo en la lista, para darle mas prioridad a determinado trabajo.
* **Editar:** Se pueden modificar los atributos del Corte salvo el "Id", el estado puede cambiarse a "Ingresado", "Listo" o "Cancelado".
* **Cancelar:** Se pone el estado en estado "Cancelado" y se saca de la lista.

## Historial de Trabajos
Los Trabajos procesados, cancelados van a parar a una lista de historial de cortes

## Stock
Si se cortan mas placas de las necesarias, esas placas van a parar a una lista de stock, de la cual se van a descontar para Trabajos futuros.

# Funcionalidad Secundaria
## Filtros
Tanto la lista principal como el historial van a tener filtros.
Los filtros pueden ser por todos los atributos del Corte

## Búsqueda
Se va a poder hacer búsqueda por descripción tanto en la lista principal como en el historial.