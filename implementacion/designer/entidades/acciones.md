---
description: Acción en grid - formulario.
---

# Acciones

Las acciones de tipo formulario se crean al momento de editar una entidad, en el apartado acciones.

Para crear una acción de tipo formulario se debe hacer clic en el botón " rear acción", Lappiz abre una nueva vista con los siguientes campos.

![Crear acción](<../../../.gitbook/assets/Screen Shot 2021-02-08 at 1.13.24 AM.png>)

| Propiedad          | Descripción                                                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Nombre             | Nombre con el que se identifica la acción (visible para el usuario final)                                                                    |
| Icono de la acción | Icono que se muestra en el sub-menú de acciones.                                                                                             |
| Tipo               | Tipo de acción que desea ejecutar (Código, navegación, Workflow)                                                                             |
| Flujo de trabajo   | Debe de seleccionar de la lista el flujo de trabajo que corresponda, esta opción solo sale si selecciona un tipo diferente al de navegación. |

### Acción de tipo navegación

Permite hacer navegación rápida entre vistas del sistema sin necesidad de recurrir al menú. Al crear una acción de tipo navegación solicita:

| Propiedad           | Descripción                                                                           |
| ------------------- | ------------------------------------------------------------------------------------- |
| Entidad a navegar   | Lista de todas las entidades existentes en el sistema                                 |
| Modo de navegación  | Debe de seleccionar entre las dos opciones : Nuevo y editar                           |
| Parámetro adicional | Debe de seleccionar entre tres opciones : Descripción , Nombre y nombre de la entidad |

### Acción de tipo código

Se refiere a las acciones que ejecutarán reglas de tipo general. Al seleccionar la opción se muestra un combo para seleccionar la regla general a ejecutar.

{% hint style="warning" %}
Se recomienda no seleccionar una regla de tipo general que contenga parámetros, ya que en un botón estos valores siempre serán nulos
{% endhint %}

| Propiedad        | Descripción                                                                            |
| ---------------- | -------------------------------------------------------------------------------------- |
| Reglas generales | Lista todas las reglas de tipo general que existen en la entidad que se está editando. |
