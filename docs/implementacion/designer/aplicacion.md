---
description: Sistema de información a implementar.
---

# Aplicaciones

<div class="video-container">
  <iframe src="https://www.youtube-nocookie.com/embed/D9QQoXD2nyg" title="Video de YouTube" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

Al momento de ingresar a la plataforma, Lappiz proporciona la opción de usar una aplicación ya existente o crear una nueva aplicación.

![Selección de aplicaciones.](<../../assets/Screen Shot 2021-02-03 at 1.46.24 AM.png>)

### Crear aplicación.

Al dar clic en el botón "Crear", el sistema dirige al escritorio de trabajo y solicita información básica para crear la aplicación, la que respecta a:

| Propiedad                    | Descripción                                                                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Aplicación con base de datos | <p>Brinda dos opciones:</p><ol><li>Imported. (No crea base de datos puesto que se conecta a una existente)</li><li>New (Crea una nueva base de datos en la instancia donde se le especifique)</li></ol> |
| Nombre                       | Nombre de la aplicación                                                                                                                                                                                 |
| Código                       | Código de la aplicación                                                                                                                                                                                 |
| Color aplicación             | Color primario de la aplicación                                                                                                                                                                         |
| Color secundario aplicación  | Color secundario de la aplicación                                                                                                                                                                       |
| Logo de la aplicación        | Logo principal de la aplicación                                                                                                                                                                         |
| Ícono tab                    | Ícono para el tab del navegador                                                                                                                                                                         |
| Imagen fondo login           | Personalizar la imagen de respaldo del login                                                                                                                                                            |
| Página por defecto           | Página de aterrizaje al momento de iniciar sesión                                                                                                                                                       |
| Plan                         | <p>Brinda tres opciones.</p><ol><li>Basic</li><li>Premium</li><li>Standard</li></ol>                                                                                                                    |
| Título aplicación            | Título para el tab del navegador                                                                                                                                                                        |
| Incluir redes sociales       | Remover footer de redes sociales de Lappiz en el login                                                                                                                                                  |
| Cadena de conexión           | Datasource de lugar de almacenamiento donde Lappiz va a crear el modelo de la base de datos.                                                                                                            |
| Modificar base de datos      | Si este check está deshabilitado Lappiz no efectúa cambios en el modelo de la base de datos.                                                                                                            |
| Multitenant                  | Habilitar la aplicación para el uso de tenedores.                                                                                                                                                       |
| Nombre del servidor          | Nombre del servidor de la base de datos o dirección IP                                                                                                                                                  |
| Nombre de la base de datos   | Nombre de la base de datos                                                                                                                                                                              |
| Servidor de inicio de sesión | Usuario del servidor                                                                                                                                                                                    |
| Contraseña del servidor      | Contraseña del servidor                                                                                                                                                                                 |
| Formulario de registro       | Crear vista tipo formulario para el registro anónimo de usuarios                                                                                                                                        |
| Formulario inicio de sesión  | Formulario inicio de sesión personalizado                                                                                                                                                               |

![Crear nueva aplicación](<../../assets/Screen Shot 2021-02-03 at 1.51.30 AM.png>)

### Editar aplicación.

Al editar una aplicación, Lappiz ofrece parámetros adicionales de configuración.

| Propiedad                         | Descripción                                                |
| --------------------------------- | ---------------------------------------------------------- |
| Servidor SMTP de envío de correo  | Nombre del servidor para configurar el envío de correos    |
| Puerto de envío de correo         | Número de puerto para la configuración del envío de correo |
| Envío de correos cifrado (Seguro) | Opción para habilitar el cifrado al enviar correos         |
| Usuario de envío de correo        | Nombre del usuario para el envío de correos                |
| Clave de envío de correo          | Clave del usuario para el envío de correos                 |

![Edición de propiedades de aplicación](<../../assets/Screen Shot 2021-02-03 at 2.08.40 AM.png>)

{% hint style="success" %}
El resultado general de Lappiz al momento de crear una aplicación nueva o no, incluye:

* [x] Creación y despliegue de API de transaccional.
* [x] Creación y despliegue de servicio CouchDB.
* [x] Creación de módulo de gestión de usuarios, roles, permisos y autenticación.
* [x] Creación ó conexión a base de datos de alojamiento de datos.
* [x] Conexión con base de datos de seguridad y configuración de la aplicación.
{% endhint %}
