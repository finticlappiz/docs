---
description: Filtros datos transaccionales.
---

# Filtros

En Lappiz los filtros de tipo formulario se crean al momento de editar una entidad, en el apartado filtros. Al momento de crear un filtro se solicita la siguiente información

| Campo        | Descripción                                                                 |
| ------------ | --------------------------------------------------------------------------- |
| Nombre       | El nombre con que se identifica el filtro                                   |
| Descripción  | Descripción detallado del filtro                                            |
| Api          | Apis vinculadas en el sistema para hacer filtros                            |
| Stringfilter | campo donde se guardan las opciones seleccionadas a la entidad seleccionada |

Los filtros tiene una base de Odata, para crear los filtros se debe seguir **#UrlBase#**/NombreEntidad\_Lappi&#x7A;**?**+_condiciones adicionales_

Las condiciones adicionales del filtro pueden incluir reglas con diferentes opciones según la necesidad

| Condición                       | Descripción                                                                                                          |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Equals                          | Esta opción es comparativa, para validar que el contenido de la tabla sea igual a la que se ponga en el tercer campo |
| Not equals                      | Esta opción es para sacar las diferencias con el texto que se ponga en el tercer campo.                              |
| In                              | Condicional para agrupar varias opciones separadas por punto y coma                                                  |
| Case-insensitive equals         | La misma opción de Equals pero sensitivo a minúsculas y mayúsculas                                                   |
| Case-insensitive does not equal | La misma opción que Not equals pero sensitivo a minúsculas y mayúsculas                                              |
| Starts with                     | Condicional que compara el inicio de la cadena con el texto que pongan el tercer campo.                              |
| Does not start with             | Condicional que compara las cadenas que no empiezan con el valor especificado en el tercer campo de texto.           |
| Ends with                       | Condicional que compara el final de la cadena con el valor especificado en el tercer campo de texto.                 |
| Does not end with               | Condicional que compara las cadenas que no terminan con el valor que se coloque en el tercer campo de texto.         |
| Contains                        | Condicional que compara que las cadenas de texto contenga el valor que se coloque en el tercer campo de texto.       |
| Has length                      | Condicional que compara la longitud de las cadenas que tenga el valor que se coloque en el tercer campo de texto.    |

**#UrlBase#**&#x4E;ombreEntidad?$filter= NombreEntidad.NombreCampo \*operador\* \*valor condición\*
