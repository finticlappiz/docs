---
description: De la contratación.
---

# Carrusel

<div class="video-container">
  <iframe src="https://www.youtube-nocookie.com/embed/gFZxj1REgNU" title="Video de YouTube" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

Este campo permite guardar una galería de imágenes y/o videos.

### Propiedades <a href="#propiedades" id="propiedades"></a>

El campo tipo carrusel hora hereda las [propiedades básicas](https://docs-lappiz.gitbook.io/lappiz/implementacion/designer/entidades/campos#propiedades-basicas) de todos los controles, y adicionalmente cuenta con las siguientes.

| Propiedad         | Descripción                                                                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Valor por defecto | Aquí se puede colocar cualquier valor, el control carga exactamente lo mismo en los formularios                                                                                       |
| External Storage  | Define si los archivos multimedia se almacenaran adicionalmente de manera remota, por ahora solo se cuenta con la opción de AMS Lappiz (Azure Media Services con la cuenta de Lappiz) |
| Is Multiple       | Define si el carrusel permite en caso de estar activado cargar varios archivos de lo contrario solo admite cargar uno.                                                                |
| Format            | Filtra los formatos de los archivos que permite cargar el carrusel. Para la opción imagen los formatos habilitados son jpg, jpeg y png y para video es mp4.                           |
