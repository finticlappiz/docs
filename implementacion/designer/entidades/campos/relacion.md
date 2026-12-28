---
description: Control de Foreign Keys
---

# Relación

{% embed url="https://www.youtube.com/watch?index=24&list=PLByTSH-5tcOSp0iqIEsucRj65SkNg8HMr&v=yYQdWwbhzbA" %}

Es aquel campo que permite guardar un campo relacionado con otra entidad. Es uno de los campos más funcionales de Lappiz ya que permite generar componentes de grids de detalles, aplicar filtros y afecta el modelo de la base de datos con Foreign Key Constraint.

### Propiedades <a href="#propiedades" id="propiedades"></a>

El campo tipo relación hereda las [propiedades básicas](https://docs-lappiz.gitbook.io/lappiz/implementacion/designer/entidades/campos#propiedades-basicas) de todos los controles, y adicionalmente cuenta con las siguientes.

| Propiedad         | Descripción                                                                                                 |
| ----------------- | ----------------------------------------------------------------------------------------------------------- |
| Aplicación        | Lista de todas las aplicaciones disponibles para relacionar. (campo obligatorio.)                           |
| Entidad           | Lista de las entidades disponibles para seleccionar. (campo obligatorio y dependiente del campo Aplicación) |
| Template          | debe seleccionar los campos que se desean mostrar en el control (solo es permitido hasta tres campos)       |
| Filtro Cascada    | permite seleccionar los campos que sean dependientes.                                                       |
| Valor por defecto | Aquí se puede colocar cualquier valor, el control cargará exactamente lo mismo en los formularios           |

