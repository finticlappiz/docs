---
description: Lappiz^2
---

# Fórmula

Es aquel campo que permite guardar una cadena con fórmula matemática o un texto concatenado el cual es evaluado según los campos que sean adicionados.

### Propiedades <a href="#propiedades" id="propiedades"></a>

El campo tipo fórmula hereda las [propiedades básicas](https://docs-lappiz.gitbook.io/lappiz/implementacion/designer/entidades/campos#propiedades-basicas) de todos los controles, y adicionalmente cuenta con las siguientes.

| Propiedad       | Descripción                                                                                                                                                |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Generar Fórmula | Es un botón el cual abre una ventana modal, la cual contiene un formulario para construir la ecuación según el tipo de fórmula que el usuario desee crear. |

Al dar click sobre el botón generar fórmula se abrirá una ventana modal la cual tiene las opciones para configurar la ecuación.

![Construir ecuación](<../../../../.gitbook/assets/Screen Shot 2021-02-05 at 2.23.58 AM.png>)

Por defecto se asume que la fórmula que se desea hacer, es una fórmula matemática, esta se compone de los siguientes controles:

**Operaciones básicas:** Son 6 botones ubicados en la parte superior del formulario los cuales al presionarlos adicionaran su respectivo signo al cuadro de texto.

**Parámetro o contante:** Esta lista desplegable cuenta con las constantes o parámetros que posee JavaScript en su clase Math para crear fórmulas matemáticas. (Al ser contante tiene un valor fijo no modificable).

**Bloquear eliminación del campo / Bloquear configuración del campo:** Estos dos campos de tipo check, sirven para evitar que el campo sea eliminado para el primer caso y/o configurado para el segundo.

**Campo a Operar:** En esta lista desplegable están los campos que son operables matemáticamente. (campos numéricos y de texto) adicional se encuentran campos tipo lista (simple).

**Función:** En esta lista desplegable están las funciones que posee JavaScript en su clase Math. Se deben adicionar en conjunto con un campo, para ello se debe seleccionar el campo, luego la fórmula y dar click en el botón generar. La sintaxis con la cual debe quedar una función con un campo es: Math.cos(#Decimal#), no se puede eliminar la palabra Math ya que no se reconocería como función. Los campos deben ir siempre entre los signos #.

Fórmula completa con funciones y constantes:

Math.PI\*Math.cos(#Decimal#)/Math.sin(#Impuesto#).

En caso tal de que el usuario desee crear una fórmula para concatenar campos de texto se le debe activar el check que se encuentra ubicado en la parte superior derecha de la ventana y el formulario tomara la siguiente forma:

![Fórmula para concatenar](<../../../../.gitbook/assets/Screen Shot 2021-02-05 at 2.26.56 AM.png>)

En este formulario se debe seleccionar los campos de la lista desplegable que componen la formula, cada campo que se adicione se mostrara en el cuadro de texto Formula teniendo en cuenta que solo se podrán adicionar de tipo texto y siguen la siguiente sintaxis; "#Campo1#+#Campo2#" (los campos deben ir entre el sigo #). El cuadro de texto aparece disponible para editar, dando la oportunidad de eliminar o personalizar más la información, teniendo en cuenta que la información adicional se debe adicionar después de un signo de más, y que los únicos datos que están entre signos de numeral (#) son los campos, como la siguiente linea: "#Campo1#+#Campo2# _+ Información adicional escrita por el usuario_".
