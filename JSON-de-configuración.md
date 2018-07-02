El archivo **config.js** permite modificar la UI de cada aplicación, la apariencia de la misma (colores, título de contenido, los diferentes textos que aparecen, el lenguaje...) y el archivo **questions.js** que permite definir noticias personalizadas.

Estos dos archivos se encuentran en /app/config/config.js y /app/config/questions.js respectivamente.

En las siguiente tablas se explican las diferentes opciones que pueden ser especificadas en los archivos mencionados y su configuración:


**ARCHIVO config.js** (UI de la aplicación)

| Key           | Descripción |
|:-------------|:-------------|
| question_array | Array de preguntas dentro de **questions.js** que se quiere renderizar |
| name | Nombre de la aplicación |
| app_logo | URL con el logo que se quiera integrar en la webapp |
| type_app_text | Tipo de contenido en torno al cual se enfocan las noticias | 
| initial_text | Texto principal de la webapp que aparece en la página principal antes de iniciar el juego |
| with_reset_button | True/False para habilitar o deshabilitar este botón |
| with_fullscreen | True/False para habilitar o deshabilitar este botón |

<br/>

**ARCHIVO questions.js** (noticias de la webapp)

| Key           | Descripción |
|:-------------|:-------------|
| path | Link de la noticia original o IMG de la noticia original |
| type | Tipo de contenido que se va a renderizar (img/iframe) |
| source_name | Título de la noticia que se va a visualizar |
| source_url | Link de la noticia original o IMG de la noticia original| 
| secure | Si la URL introducida en los campos anteriores es segura o no (true/false) | 
| true_or_false | Si la noticia es verdadera o falsa (true/false) | 
| score | La puntuación de cada noticia (number) | 
| feedback_path | URL del sitio web o IMG que desmiente la noticia en caso de que sea falsa, si no, dejar en blanco | 
| feedback_search | URL de una búsqueda rápida en Google, que desmiente la noticia en caso de que sea falsa, si no, dejar en blanco | 
| feedback_sitename | Nombre de la web (fuente) que desmiente la noticia en caso de que sea falsa, si no, dejar en blanco | 

