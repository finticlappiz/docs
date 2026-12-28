---
description: Listas - Formularios
---

# Vistas

Las vistas en Lappiz son expresiones gráficas que permiten al usuario final la obtención ordenada de información, consulta de datos, exportación de informes, filtros, formularios de recolección de información y acceso a las [acciones](https://simon-sanchez.gitbook.io/lappiz/implementacion/designer/entidades/acciones).

Al dar clic en crear una vista al [modificar una entidad](https://simon-sanchez.gitbook.io/lappiz/implementacion/designer/entidades#modificar-entidad), Lappiz solicita la siguiente información básica

| Propiedad              | Descripción                                                                                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nombre                 | Nombre de la vista que será visible para el usuario final. (Se sugiere nombre plural para vistas tipo lista y singular para vistas tipo formulario)                    |
| Código                 | Código de la vista para configuración                                                                                                                                  |
| Descripción            | Descripción de la razón de la vista                                                                                                                                    |
| Tipo                   | <p>El tipo de vista define el control a diseñar. Las opciones son:</p><ol><li>Lista.</li><li>Formulario.</li></ol>                                                     |
| Filtro                 | Asignar [filtro](https://simon-sanchez.gitbook.io/lappiz/implementacion/designer/entidades/filtros) a la vista para segmentar la colección de datos consultados.       |
| Ocultar botón cancelar | Check para ocultar el botón de cancelar                                                                                                                                |
| Vista por defecto      | Marcar vista por defecto permite establecerla como vista por default para abrir en el menú o en los botones de crear y editar cuando no se especifica la vista a usar. |

![](<../../../../.gitbook/assets/Screen Shot 2021-02-03 at 1.37.19 PM.png>)

El tipo de de vista define el control de diseño o escritorio de trabajo donde los recursos ofrecidos por Lappiz varían según la necesidad de tipo, para ello se cuenta con el control de diseño para listas y formularios.

{% content-ref url="vistas-tipo-lista.md" %}
[vistas-tipo-lista.md](vistas-tipo-lista.md)
{% endcontent-ref %}

{% content-ref url="vistas-tipo-formulario.md" %}
[vistas-tipo-formulario.md](vistas-tipo-formulario.md)
{% endcontent-ref %}

