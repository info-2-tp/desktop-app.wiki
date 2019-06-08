# Glosario
* **App:** Esta aplicación desktop
* **Bloque:** Bloque de goma espuma 
* **Corte:** Representa cómo se va a cortar un bloque de goma espuma, incluye la altura del bloque y la altura de los cortes que se le va a hacer.
* **Maquina:** Sistema embebido, la cortadora y su software.


# Funcionalidad Básica
El sistema va a organizar los diferentes cortes que se van a ir programando para que la Maquina los tome.
Cuando la Maquina pida un corte por (por usb) esta va a buscar en una lista ordenada el primer corte que cumpla con la altura del bloque, y lo entrega a la maquina (por usb) cambiando el estado del corte a "procesando".

Una vez procesado vez procesado el corte, la Maquina informa que finalizó, entonces la App pone el corte en estado "terminado", y lo saca de la lista.

## Carga de cortes
Se pueden cargar Cortes en forma manual o en forma batch

### Carga manual
1. Se presiona el botón para agregar Corte
2. Se muestra el formulario en el que se va a poder ingresar la altura del cubo (opcional por defecto la altura por defecto del bloque), la altura de cada uno de los cortes, (opcional) el estado y la cantidad de bloques que debe cortar (opcional) por defecto 1. Si la suma de los cortes da mayor a la altura del bloque, se debe informar el error y no guardar el Corte.
**Nota:** El estado podrá ser "ingresado" o "listo" (por defecto ingresado)
3. Al guardar el Corte se agrega en la lista, en el estado ingresado.

### Carga Batch (por archivo csv)
1. Se presiona el botón para la carga batch
2. Se ingresa el archivo csv
3. La App carga los cortes cargados en el archivo csv dejándolos en el estado establecido o en su defecto "ingresado"
4. Si hubo errores se debe continuar la carga y al finalizar se debe informar los errores y el numero de linea del csv que ocasionó el error.

## Estados del los Cortes
* **Ingresado:** Se cargó el Corte, pero no es elegible para procesar.
* **Listo:** Se cargó el Corte y puede ser elegido para procesar.
* **Procesando:** El Corte fue entregado a la Maquina y esta está haciendo el corte.
* **Terminado:** El Corte ya se realizó (estos cortes no aparecen en la lista).
* **Cancelado:** Se canceló el corte (estos cortes no aparecen en la lista).
* **Error:** El Corte se entregó a la Maquina, pero esta informó un error (estos cortes no aparecen en la lista).

## Atributos de los Cortes 
* **Id:** Identifica univocamente un Corte
* **Altura:** Altura del Bloque en milímetros
* **Cortes:**  Lista de tamaños de cortes en milímetros
* **Estado:** Estado del Corte
* **Descripción:** (Opcional) para que se pueda buscar un campo especifico.

## Acciones sobre los Cortes
* **Mover:** Se puede cambiar la posición del corte en la lista, para darle mas prioridad a determinado corte.
* **Editar:** Se pueden modificar los atributos del Corte salvo el "Id", el estado puede cambiarse a "Ingresado", "Listo" o "Cancelado".
* **Cancelar:** Se pone el estado en estado "Cancelado" y se saca de la lista.

## Historial de Cortes
Los cortes procesados, cancelados van a con error van a parar a una lista de historial de cortes

# Funcionalidad Secundaria
## Filtros
Tanto la lista principal como el historial van a tener filtros.
Los filtros pueden ser por todos los atributos del Corte

## Búsqueda
Se va a poder hacer búsqueda por descripción tanto en la lista principal como en el historial.