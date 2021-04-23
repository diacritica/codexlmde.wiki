El contenido de tipo aventura está compuesto por tres archivos: 
* El fichero markdown (.md) 
* Una imagen de portada (.jpg)
* El fichero que contiene la aventura para descargarla (.pdf). 

Solo el markdown es obligatorio y los otros dos archivos pueden no suministrarse.

Una forma útil de enviar estos ficheros para su posterior incorporación al codex, es nombrarlos de igual manera: _el_legado_perdido.md_, _el_legado_perdido.jpg_ y _el_legado_perdido.pdf_ y empaquetarlos en un fichero ZIP: _el_legado_perdido.zip_. 

# Fichero Markdown
Este fichero contiene dos secciones: La información de metadatos para clasificar la aventura y una descripción completa del contenido de la aventura.
La sección con metadatos contiene los siguientes campos (Los que están en negrita son obligatorios):

* **title**: Título de la aventura
* summary: Un resumen del contenido de la aventura. Se puede coger un extracto de la descripción completa de la aventura.
* authors: Lista de autores de la aventura. 
* **date**: Fecha de publicación de la aventura
* **type**: Este campo debe contener el texto ‘post’ obligatoriamente
* categories: Lista de categorias de la aventura (por ejemplo: Comunidad, Clásicos de la Marca, etc)
* tags: Lista de etiquetas que ayuden a clasificar las aventuras (por ejemplo: oneshot, dugeon, batalla, etc)
* **minlevels**: Nivel mínimo de los personajes para jugar la aventura.
* **maxlevels**: Nivel máximo de los personajes para jugar la aventura
* prices: Precio de la aventura (o ‘gratis’ si no tiene coste)
* **session**: Número aproximado de sesiones que puede llevar completar la aventura
* **mincharacters**: Número mínimo de personajes
* **maxcharacters**: Número máximo de personajes
* eval: Si es una aventura ofical (‘oficial’) o no (‘no oficial’) 
* cover: Nombre del fichero .jpg que contiene la portada. No hay que poner ninguna ruta, solo el nombre completo.
* download: Nombre del fichero .pdf que contiene la aventura. No hay que poner ninguna ruta, solo el nombre completo.
* moreinfo: Url que enlaza a alguna página con información adicional. Puede ser enlace a una página de compra si la aventura no es gratuita.
* license: Licencia del documento ("OGL”, "CC-BY-NC-SA”, “Todos los derechos reservados”, etc)
* **draft**: Indica si la aventura se debe guardar, pero no mostrar (true) o si directamente se puede también mostrar en la web (false).

Aquellos campos que contienen una lista (authors, categories y tags), deben introducirse, cada elemento, con un guión delante. Por ejemplo:
 
```yaml
tags:
- iniciación
- dungeon
- torre
```

Aquí hay un ejemplo de cómo es el fichero para la aventura _El legado perdido_: https://raw.githubusercontent.com/diacritica/codexlmde/master/codex/content/es/posts/el-legado-perdido.md


Todo el documento sigue el formato yaml (https://es.wikipedia.org/wiki/YAML). Hay multitud de recursos en la web explicando su sintaxis,
# Imagen de portada
La imagen de portada será un fichero .jpg con tamaño 2000 x 756 píxeles. Como efecto estilístico lo mejor es coger un trozo significativo de la portada del tamaño antes expuesto, sin textos, solamente con alguna imagen evocadora.
# Fichero de descarga
Fichero, en formato PDF, conteniendo la aventura.
