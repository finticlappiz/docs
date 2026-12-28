---
description: Control de vistas tipo formulario
---

# Vistas tipo formulario

<div class="video-container">
  <iframe src="https://www.youtube-nocookie.com/embed/ZEGBtNzvurk" title="Video de YouTube" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

### Escritorio general de trabajo.

El escritorio general de trabajo del diseñador de formularios permite acceder a la colección de funcionalidades de la entidad.

#### Campos.

Espacio para seleccionar todos los campos que se creen para la entidad en la que se encuentre trabajando. Si existen [campos relación](https://docs-lappiz.gitbook.io/lappiz/implementacion/designer/entidades/campos/relacion), Lappiz permite usar campos de esa entidad relacionada para hacer lectura de los datos, por defecto se cargan sin la posibilidad de editar.

Si se requiere agregar los campos de la entidad relacionada con el fin de hacer el registro de las dos entidades simultáneamente, solo es necesario arrastrar los campos que deseados para hacer el registro de esta sin necesidad de arrastrar el campo relación de las dos entidades. Luego de agregar los campos, es necesario abrir la configuración de cada campo desde el botón![](https://docs.lappiz.io/assets/configfield2.2.PNG) y habilitar el campo "Editable".

![](<../../../../assets/Screen Shot 2021-02-05 at 12.50.50 AM.png>)

#### Detalles.

Lappiz permite usar las [grid de detalles](https://docs-lappiz.gitbook.io/lappiz/implementacion/designer/entidades/campos/grid-de-detalles) previamente configuradas en el sistema para alimentar entidades relacionadas.

#### Acciones.

Lappiz permite usar las [acciones](https://docs-lappiz.gitbook.io/lappiz/implementacion/designer/entidades/acciones) previamente creadas con las reglas de negocio a ejecutar en el sistema.

#### Control personalizado.

Lappiz permite agregar control personalizado de código partiendo como fuente base el uso de HTML, CSS, JavaScript, JQuery y uso de clases de hojas de estilo de Kendo Telerik UI, Bootstrap. Las vistas personalizadas se asumen como un espacio de el formulario el cual se ubica y presenta al usuario final donde el desarrollador haya soltado el componente.

Una vez agregamos nuestro control daremos clic en el icono ![](https://docs.lappiz.io/assets/IconoPersonliazar1.png) El cual desplegara la siguiente ventana, la cual nos permite editar nuestro control.

![Vista personalizada](<../../../../assets/Screen Shot 2021-02-04 at 4.33.13 PM.png>)

| Propiedad      | Descripción                                                                                        |
| -------------- | -------------------------------------------------------------------------------------------------- |
| Debug          | bit que permite hacer debug al formulario                                                          |
| Contenido HTML | En este campo se permite escribir código html y javascript el cual se implementa en el formulario. |

#### Secciones.

Lappiz nos permite crear secciones para fragmentar el formulario en partes las cuales se ordenan alfabéticamente en el [Runtime](https://docs-lappiz.gitbook.io/lappiz/implementacion/runtime).&#x20;

Para agregar nuevas secciones se debe dar clic en el ![](https://docs.lappiz.io/assets/addsection2.PNG) al lado derecho de la última sección en el formulario, para eliminar se da clic en ![](https://docs.lappiz.io/assets/DeleteSeccion.PNG)respectivamente de cada sección y para configurar la sección (títulos y colspan) se debe dar clic en el botón ![](https://docs.lappiz.io/assets/configSection2.PNG).

![Secciones](<../../../../assets/Screen Shot 2021-02-04 at 4.36.11 PM.png>)

#### Tabs.

Cuando se tiene una configuración amplia en el formulario, Lappiz ofrece tabs para clasificar la información en vistas separadas dentro de un mismo formulario que, a diferencia de las secciones quienes se agrupan en una vista en común.&#x20;

Para agregar nuevos tabs se debe dar clic en ![](https://docs.lappiz.io/assets/newtab.PNG) al lado derecho del último tab en el formulario, para eliminar se da clic en ![](https://docs.lappiz.io/assets/deletetab.PNG)respectiva de cada tab y para configurar los tabs (nombre) se debe dar clic en el botón <img src="../../../../assets/Screen Shot 2021-02-05 at 12.41.21 AM.png" alt="" data-size="line">&#x20;

![](<../../../../assets/Screen Shot 2021-02-04 at 4.44.04 PM.png>)

### Configuración de controles.

Todos los campos que se asocian a un formulario tienen en su encabezado superior derecho el botón![](https://docs.lappiz.io/assets/IconoPersonliazar1.png) para acceder a los ajustes. La configuración de controles permite personalizar el campo al que se accede y crear eventos de control dentro de ellos.

#### Personalizar control.

<div align="center"><img src="../../../../assets/Screen Shot 2021-02-05 at 1.06.07 AM.png" alt="Configurar control"></div>

| Propiedad         | Descripción                                                                                                                                                                                                                                                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nombre            | Cambiar el label del campo                                                                                                                                                                                                                                                                                                                        |
| Tipo de control   | Seleccionar el tipo de control que asumirá el campo en el formulario                                                                                                                                                                                                                                                                              |
| Vista de detalles | Especificar la vista de detalle que se debe abrir siempre y cuando el tipo de control sea "Detalles"                                                                                                                                                                                                                                              |
| Importar          | <p>Habilita tres opciones</p><ol><li>Desactivo.</li><li>Importar registros. (Permite carga masiva de registros de un archivo de excel)</li><li>Ejecutar acción. (Listas las <a href="https://docs-lappiz.gitbook.io/lappiz/implementacion/designer/entidades/acciones">acciones</a> del sistema y ejecuta la regla de negocio asignada)</li></ol> |

![Evento de tipo control](<../../../../assets/Screen Shot 2021-02-05 at 1.15.00 AM.png>)

#### Eventos de tipo control.

Para crear un nuevo evento se debe hacer clic en el botón crear evento, posteriormente Lappiz abre una venta con los siguientes campos

![Crear eventos de tipo control](<../../../../assets/Screen Shot 2021-02-05 at 1.18.59 AM.png>)

| Campo          | Descripción                                                |
| -------------- | ---------------------------------------------------------- |
| Tipo           | Es el tipo de evento que se implementara                   |
| Descripción    | Es un breve comentario sobre el funcionamiento del evento  |
| Implementación | Es el código que se ejecutara cuando se utilice el evento. |

Para editar o eliminar un evento hacer clic en los botones ![](https://docs.lappiz.io/assets/Screenshot_1.png) que se encuentran en la grid de eventos
