Para personalizar cada aplicación es necesario crear un archivo .json, como por ejemplo **news.json**, en el que se define la configuración individualizada de cada webapp (título de contenido, los diferentes textos que aparecen, el lenguaje, noticias específicas...). Se pueden ver varios ejemplos de archivos de configuración probados [aquí](https://github.com/ging/true_false_game_react/tree/master/app/config/examples).

Este archivo se coloca en /app/config/examples/xxx.json sustituyendo xxx por el nombre deseado. Y se tiene que cambiar la configuración de config_vars.json según se indica [aquí](https://github.com/ging/true_false_game_react/wiki/JSON-de-configuraci%C3%B3n-para-desarrolladores) para apuntar a xxx.json (o el nuevo nombre que hayamos usado).

Adicionalmente si la app lo permite se le podrán pasar estos contenidos en un archivo de configuración por la URL, esto se hace [así](https://github.com/ging/true_false_game_react/wiki/Parámetro-de-configuración-por-URL).

Ver ejemplos de archivos de configuración [aquí](https://github.com/ging/true_false_game_react/tree/master/app/config/examples).

En las siguiente tablas se explican las diferentes opciones que pueden ser especificadas en el archivo mencionado y su configuración:
**ARCHIVO news.json** (noticias de la webapp y parte de la UI de la misma)


| Key           | Descripción |
|:-------------|:-------------|
| name | Nombre de la aplicación |
| type_app_text | Tipo de contenido en torno al cual se enfocan las noticias, va a aparecer al lado del logo de la aplicación | 
| initial_text | Texto principal de la webapp que aparece en la página principal antes de iniciar el juego |
| modal_inst | Instrucciones que vana a aparecer en el modal principal, aquí se explica cómo funciona el juego y los objetivos del mismo |
| with_reset_button | True/False para habilitar o deshabilitar este botón |
| with_fullscreen | True/False para habilitar o deshabilitar este botón |
| feedback2_right | Feedback que se le da al usuario cuando la noticia es correcta. Ej: "la noticia es real" |
| feedback2_wrong | Feedback que se le da al usuario cuando la noticia es incorrecta. Ej: "la noticia es falsa" |
| progress_text | Texto en el modal de progreso que introduce las noticias que quedan por contestar. Ej: "noticias contestadas" |
| task_list | Texto en el modal inicial que introduce la lista de noticias que hay que contestar. Ej: "lista de noticias por contestar" |
| message_pro | Mensaje que se le da al usuario en el modal final, cuando el juego ha terminado y ha contestado la mayoría de las preguntas bien |
| message_good | Mensaje que se le da al usuario en el modal final, cuando el juego ha terminado y ha contestado algunas preguntas bien |
| message_ok | Mensaje que se le da al usuario en el modal final, cuando el juego ha terminado y ha contestado pocas preguntas bien |
| final_video | URL del vídeo que se muestra al final como feedback para el usuario |
| questions | Array de preguntas que contiene la app. Los parámetros a configurar son los listados en la tabla a continuación |

<br/>

Array de questions dentro de **news.json** (noticias de la webapp)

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

<br/>

**ARCHIVO config_vars.json** (configuración color de la webapp)<br/>
Para configurar otros parámetros es necesario descargarse la aplicación. Puedes ver cómo modificar este archivo en la [página de configuración para desarrolladores](https://github.com/ging/true_false_game_react/wiki/JSON-de-configuraci%C3%B3n-para-desarrolladores).