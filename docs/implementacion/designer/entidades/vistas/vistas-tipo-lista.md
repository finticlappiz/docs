---
description: Control de vistas tipo lista
---

# Vistas tipo lista

<div class="video-container">
  <iframe src="https://www.youtube-nocookie.com/embed/ULl0kW9bl9o" title="Video de YouTube" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

Al seleccionar el control de vistas tipo lista, Lappiz provee nuevos parámetros para configurar la vista tipo lista sobre la cual va a trabajar.

![Datos creación de lista](<../../../../assets/Screen Shot 2021-02-03 at 1.53.41 PM.png>)

### Diseño de vista tipo lista.

Al momento de dar clic al botón "Diseñar", Lappiz abre una popup y en el botón de agregar nos permite escoger que categoría de vistas tipo lista vamos a usar, para ello brinda las siguientes opciones:

1. Carrusel.
2. Grid.
3. ListMobile.
4. Mapa.
5. Pivot.
6. Scheduler.

![Selección de categorías de listas](<../../../../assets/Screen Shot 2021-02-03 at 1.59.30 PM.png>)

### Carrusel.

![Diseñador de carrusel](<../../../../assets/Screen Shot 2021-02-03 at 2.07.18 PM.png>)

| Campo       | Descripción                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------- |
| Nombre      | Se debe seleccionar el campo que desea que se muestre como título de la imagen.             |
| Descripción | Se debe seleccionar en campo que desea que se muestre como la descripción de la imagen.     |
| Imagen      | Se debe seleccionar el campo donde se guarda la imagen que se desea mostrar en el carrusel. |

### Grid.

La vista tipo lista con categoría grid es la más usual encontrar en el desarrollo. Esta categoría ofrece la posibilidad de exportar los datos de la grid a excel y pdf, cuenta con un filtro de búsqueda general por todos los campos que se encuentran en la configuración de la grid y provee de filtros específicos para cada uno de ellos.

![Diseñador de grid](<../../../../assets/Screen Shot 2021-02-03 at 2.13.31 PM.png>)

Los campos del apartado izquierdo son los campos disponibles para mostrar en la grid, al ser seleccionados, se listan en el apartado derecho. Los campos agrupados en la selección derecha tienen la posibilidad de ser editados en grid, es decir, Lappiz permite editar registros en la grid sin necesidad de entrar a un formulario, permitiendo modificación a múltiples registros a la vez.

![Edición de datos en grid](<../../../../assets/Screen Shot 2021-02-03 at 2.23.28 PM.png>)

La grid por defecto incluye un apartado de acciones el cual permite disparar eventos de Lappiz prefigurados por la herramienta o los creados por los desarrolladores.

![Grid ejemplo](<../../../../assets/Screen Shot 2021-02-03 at 2.09.55 PM.png>)

### ListMobile.

![ListMobile](<../../../../assets/Screen Shot 2021-02-03 at 2.32.22 PM.png>)

| Campo | Descripción                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Campo | En la parte izquierda del formulario se mostrará una lista con todos los campos de la entidad cada uno con un check que al seleccionarlo indicará que ese campo se mostrará en la grid. En la parte derecha se mostrará otra lista con los campos que se han chequeado en la lista anterior, el orden en que se muestran los campos será el orden la las columnas de la grid este orden se puede modificar arrastrando el campo. |

### Mapa.

![Mapa](<../../../../assets/Screen Shot 2021-02-03 at 2.38.01 PM.png>)

En esa lista se mostrarán los campos de esa entidad que sean tipo geolocalización en este campo se guardará la dirección que se quiere marcar en el mapa

### Pivot.

![Pivot](<../../../../assets/Screen Shot 2021-02-05 at 12.57.16 AM.png>)

| Campos   | Descripción                                                                                                                                                                  |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Columnas | Especificar el campo que se va a convertir en una columna de la gird.                                                                                                        |
| Filas    | Representar la cantidad de filas que requiere tener la grid pivot, esto depende de los filtros que se agreguen. Entre más filtros, más precisa es la consulta.               |
| Valor    | Establece qué campo es el que se va a actualizar en la base de datos. Solamente se puede agregar uno.                                                                        |
| Filtros  | Con base a los campo que escoja en esta columna se aplica un filtro a la grid en donde se mostrarán los registros. Se permite agregar el número de filtros que se necesiten. |

Para agregar un campo a cada columna se debe hacer clic en el botón ![](https://docs.lappiz.io/assets/agregar.PNG) que hay debajo de cada columna. Al hacer clic en este, Lappiz enseña una nueva ventana donde se mostrará una lista con todos los campos de esta entidad y los campos de las entidades con las que tiene relación, para agregar el campo se debe hacer clic en el check que hay al frente de cada campo.

![Selección de campos](<../../../../assets/Screen Shot 2021-02-05 at 1.02.03 AM.png>)

### Scheduler.

![Calendario](<../../../../assets/Screen Shot 2021-02-05 at 1.03.17 AM.png>)

| Propiedad   | Descripción                                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------- |
| Título      | Se debe seleccionar el campo que desea se muestre como el título del recordatorio el scheduler. |
| Hora inicio | Se debe seleccionar el campo que será la hora de inicio del recordatorio.                       |
| Hora        | Se debe seleccionar el campo que será la hora de fin del recordatorio.                          |
| Descripción | Se debe seleccionar el campo que desea se muestre como la descripción del recordatorio          |
