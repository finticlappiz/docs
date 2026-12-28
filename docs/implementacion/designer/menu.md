---
description: Configurar menú.
---

# Menú

<div class="video-container">
  <iframe src="https://www.youtube-nocookie.com/embed/FoPndpwb15Y" title="Video de YouTube" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

Lappiz cuenta la opción de crear varios menús, de los cuales solo uno estará activo en la aplicación (Runtime). Al iniciar la configuración se encuentra una grid donde se encuentran todas las acciones para crear, editar, eliminar y activar un menú.

![Listado de menú](https://docs.lappiz.io/assets/docLappiz1.png)

#### Crear un nuevo menú <a href="#crear-un-nuevo-menu" id="crear-un-nuevo-menu"></a>

Para crear un nuevo menú se debe dar clic al botón 'Crear' que se observa en la anterior imagen, el cual carga una nueva vista con todos los componentes de configuración.&#x20;

![Crear nuevo menú.](https://docs.lappiz.io/assets/docLappiz2.png)

Como primer paso de configuración es indispensable agregar una descripción la cual nos ayuda a diferenciar el nuevo menú de los demás. La configuración del menú se hace de tipo árbol, agregando nodos a los cuales se les asigna un tipo ya sea modulo, entidad, vista, dashboard o funcionalidad fija. En el panel izquierdo en la palabra **Menu**, indica que es la raíz de nuestro árbol. Esta raíz no puede ser editada ni eliminada.

Para agregar los nodos(hijos) solo es seleccionar la raíz (padre), ir al campo de agregar nodo, escribir el nombre que se desee asignar y por ultimo presionar el botón Agregar Nodo. Luego se debe a asignar a cada nodo su respectiva configuración. El panel de configuración cuenta con el botón Eliminar Nodo, el cual es fundamental si se comete un error en la configuración de cada nodo.

#### Configuración tipo módulo <a href="#configuracion-tipo-modulo" id="configuracion-tipo-modulo"></a>

Los tipo módulo y la raíz son los únicos que pueden tener nodos hijos. Para asignar una configuración tipo módulo se selecciona el nodo y en el panel ubicado en la derecha se selecciona en **Tipo** la opción módulo, en la lista de **Módulos** se escoge el que sea referente al nombre. Para finalizar, dar clic en el botón aceptar.

![Tipo módulo](https://docs.lappiz.io/assets/docLappiz3.png)

**Configuración tipo entidad**

Para asignar una configuración tipo entidad se selecciona el nodo y en el panel ubicado a la derecha se escoge en **Tipo** la opción de entidad, en la lista de **Entidades** se selecciona el que sea referente al nombre. Para finalizar, dar clic en el botón aceptar.

![Tipo entidad](https://docs.lappiz.io/assets/docLappiz4.png)

**Configuración tipo vista**

Para asignar una configuración tipo vista se selecciona el nodo y en el panel ubicado al lado derecho, se escoge en **Tipo** la opción vista, en las **Entidades** se debe escoger a la entidad que pertenece y en las **Vistas** se escoge la que sea referente al nombre. Las vistas que son tipo formulario muestran el campo **Modo**, el cual si se selecciona Editar, exige el campo **Expresión** (Código JavaScript). Para finalizar, dar clic en el botón aceptar.

![Tipo vista](https://docs.lappiz.io/assets/docLappiz5.png)

**Configuración tipo dashboard**

Para asignar una configuración tipo Dashboard se selecciona el nodo y en el panel ubicado al lado derecho, se selecciona en **Tipo** la opción Dashboard, en la lista de **Dashboard** se escoge el que sea referente al nombre. Para finalizar, dar clic en el botón aceptar.

![Tipo dashboard](https://docs.lappiz.io/assets/docLappiz6.png)

**Configuración tipo funcionalidad fija**

Para asignar una configuración tipo funcionalidad fija se debe seleccionar el nodo y en el panel de la mano derecha se escoge en **Tipo** la opción Funcionalidad fija, y en la lista de **Funcionalidad fijas** se selecciona el que sea referente al nombre. Para finalizar, dar clic en el botón aceptar.

![Funcionalidad fija](https://docs.lappiz.io/assets/docLappiz9.png)

**Configuración tipo workflows Task**

Para asignar una configuración tipo **workflows Task** se selecciona el nodo al cual se le asignará el workflow, luego en el panel ubicado al lado derecho de la pantalla se escoge en **Tipo** la opción **workflow task**. Posteriormente en el mismo panel en la parte de **flujos de trabajo** cargaran todos los workflows asociados a la aplicación. En esta parte se escoge el workflow que necesite ejecutar. Finalmente, dar clic en aceptar.

Para finalizar toda la configuración del nuevo menú, dar clic en el botón Crear.

## Configurar menú tabs <a href="#configurar-menu-tabs" id="configurar-menu-tabs"></a>

Lappiz también cuenta con la opción de crear menús con tabs, los cuales quedan en la parte superior de la aplicación (Runtime), su creación y configuración es muy similar a la del menú principal.

![Listado menú tabs.](https://docs.lappiz.io/assets/Menutabs.PNG)

En esta grid se encuentran todas las acciones para crear, editar, eliminar y activar un menú tabs. Solo se puede tener un menú tabs activo.

#### Crear o editar un menú tabs <a href="#crear-o-editar-un-menu-tabs" id="crear-o-editar-un-menu-tabs"></a>

Como se aclara al inicio, la configuración de los menús tabs es muy similar ala la configuración de los menús, su única diferencia es que tiene un campo adicional que se llama Display. Este campo permite seleccionar la forma de cómo se quiere visualizar nuestro tab, las opciones son: Icono,Texto, Icono y Texto.

![Crear o editar menú tab](https://docs.lappiz.io/assets/crearMenutabs.PNG)

**Configuración Display**

Dado el caso que al configurar un nodo, se selecciona que el tipo del Display sea **Texto**, el valor que se le asignará es el del campo titulo, el cual es el nombre que aparecerá en el tab de la aplicación en el runtime. Si seleccionamos que sea de tipo **Icono,** muestra un nuevo combo en el cual se puede seleccionar el icono de nuestra preferencia, y al visualizarlo en la aplicación solo se muestra el Icono seleccionado. Si la selección es la de **Icono y Texto** muestra el combo con los iconos que se desee seleccionar, este para el valor del icono y para el valor del texto toma el que se tenga en titulo, ya en el tab de la aplicación se visualizaran las dos configuraciones.

![](https://docs.lappiz.io/assets/DisplayMenutabs.PNG)

Para la configuración de los demás campos se hace de igual forma que los menús principal, los cuales son para dar direcciones a los tabs.
