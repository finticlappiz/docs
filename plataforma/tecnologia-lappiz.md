---
description: Sistemas a la vanguardia de la tecnología.
---

# Tecnología Lappiz

## ¿Qué usa Lappiz?

Lappiz es un híbrido que recopila e integra tecnologías a la vanguardia del mercado con las mejores calificaciones y en sus últimas versiones para ofrecer implementaciones ajustadas a la transformación digital y con cobertura de licenciamientos, para ello Lappiz reúne:

* Angular 11.
* Node Js.
* Web API .Net Core.
* ASP. Net Core.
* Sql Server.
* Apache CouchDB.
* Pouch DB.
* Ionic -  Apache Cordova.
* Kendo Telerik UI.
* Power BI.

Lappiz sustenta sus componentes y los soporta bajo las "promesas Lappiz" con la finalidad de abarcar aspectos fundamentales cuando hablamos de necesidades tecnológicas que todo proveedor de software como producto, como servicio, desarrollo a la medida o construcción de sistemas de información debe cubrir.

## Promesa de arquitectura.

Lappiz como promesa de arquitectura ofrece una implementación orientada a servicios donde segmenta y cubre las especificaciones técnicas en 5 cimientos:

1. **Cimiento GUI - Runtime.** Compuesta por tecnología Angular 11, Kendo Telerik, DevExpress, Bootstrap y Pouch DB. Es el entorno de trabajo gráfico del usuario final para interactuar con las funcionalidades desarrolladas en la construcción del sistema de información.
2. **Cimiento transaccional.** Compuesta por tecnología Node Js, express, sequelize. Es una API Rest encargada de ejecutar operaciones CRUD, Lappiz Functions, reglas de integración y envío de notificaciones.
3. **Cimiento de seguridad y configuración**. Compuesta por Web Api. Net core. Es el servicio encargado de efectuar autorización y autenticación al sistema, tokenización, control de roles-perfiles, permisos y restricciones funcionales.
4. **Cimiento de diseño y modelo - Designer**. Compuesto por ASP. Net core. Es la plataforma de diseño de Lappiz en la cual se efectúan los cambios del sistema de información a desarrollar con una interfaz intuitiva y fácil de usar para aquellas personas con habilidades técnicas básicas.&#x20;
5. **Capa de performance y sincronización.** Compuesta por Apache Couch DB. Es el servicio encargado de optimizar las peticiones cliente - servidor por un modelo de peticiones gestionadas por caché.

Lappiz dentro de su definición, se compone de 4 base de datos y un servidor de Power BI para soportar la colección de data y reporting.

![](<../.gitbook/assets/Arquitectura Lappiz.png>)

## Promesa de infraestructura.

Lappiz como promesa de infraestructura cuenta con todos sus componentes de servicios, APIs, bases de datos y demás el Cloud Azure asegurando un 99.9% 7\*24 de disponibilidad donde estos porcentajes excluyen los tiempos destinados a mantenimientos programados.<br>

### **Ambiente de pruebas**

Servidor Web\
S.O Windows server 2019.\
Memoria RAM 16 GB.\
Procesador Intel(R) Xeon(R) CPU E5-2673 v4 2.30 GHz\
SSD 250 GB\
Servidor base de datos\
Server Power BI server\
Memoria RAM 16 GB\
Motor Sql Server Enterprise 2019\
Intel(R) Xeon(R) CPU E5-2673 v4 2.30 GHz\
SSD 500 GB

### **Ambiente de producción**

Servidor Web\
S.O Windows server 2019.\
Memoria RAM 32 GB.\
Procesador Intel(R) Xeon(R) CPU E5-2673 v4 2.30 GHz\
SSD 250 GB\
Servidor base de datos\
Server Power BI server\
Memoria RAM 32 GB\
Motor Sql Server Enterprise 2019\
Intel(R) Xeon(R) CPU E5-2673 v4 2.30 GHz\
SSD 1 TB

{% file src="../.gitbook/assets/FT-01-ARQ.pdf" %}
Guía FT-01-ARQ
{% endfile %}

## Promesa de contingencia.

Lappiz como promesa de contingencia cuenta con planes de acción de respaldo y planes de acción de continuidad operativa, para ello se cuenta con:

### Plan de acción de respaldo.

Para el plan de acción de respaldo, Lappiz cuenta con un sistema de backups diferencial y completo sincronizado entre ambientes con una periodicidad de 1 hora (diferencial) y 1 día (completo) respectivamente.

### Plan de acción de continuidad operativa.

Para el plan de acción de continuidad operativa, Lappiz cuenta con plan de contingencia que define los pasos definidos de control de impactos y se apoya en el cronograma de vulnerabilidades de impacto para certificar que las acciones y medidas para la continuidad operativa cubren la necesidad de continuidad del negocio para las diferentes compañías que funcionan bajo la herramienta.

Apoyando la continuidad operativa, Lappiz cuenta con un mirror sincronizado con el ambiente de producción para resolver aquellos casos de impacto de severidad alta y para los demás grados de severidad se definen ANS de atención para respuesta a los clientes desde el área de soporte de Lappiz.

#### Relación de documentos para el plan de continuidad y contingencia.

{% tabs %}
{% tab title="Plan de continuidad" %}
{% file src="../.gitbook/assets/Plan de contingencia.pdf" %}
Plan de continuidad
{% endfile %}
{% endtab %}

{% tab title="FT-01-ANS-PRT" %}
{% file src="../.gitbook/assets/FT-01-ANS-PRT.pdf" %}
FT-01-ANS-PRT
{% endfile %}
{% endtab %}
{% endtabs %}
