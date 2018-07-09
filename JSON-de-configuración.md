Para personalizar cada aplicación es necesario crear un archivo .json, como por ejemplo **news.json**, en el que se define la configuración individualizada de cada webapp (título de contenido, los diferentes textos que aparecen, el lenguaje, noticias específicas...), por otro lado es necesario modificar el archivo **config_vars.json**, que permite editar el color secundario y define qué archivo .json se va a cargar en ese momento.

Estos dos archivos se encuentran en /app/config/examples/news.json y /app/config/config_vars.json respectivamente. Se pueden crear nuevos archivos .json en la carpeta de examples para generar nuevas aplicaciones.

El archivo **news.json** que proporciona el pull de preguntas que hace la aplicación se puede cambiar directamente por URL pasándo un parámetro con la dirección del JSON de configuración. Si generamos un nuevo JSON con un array de preguntas (siguiendo la estructura presentada en esta documentación) y lo subimos a un servicio como [http://myjson.com/](http://myjson.com/) se lo podemos pasar por URL a nuestra app con un parámetro especial que se llame "questions". Un ejemplo de esto sería nuestra app:
[http://educainternet.es/scorm/packages/79/index.html](http://educainternet.es/scorm/packages/79/index.html)
Que se podría personalizar con el JSON siguiente: [https://api.myjson.com/bins/mgbdu](https://api.myjson.com/bins/mgbdu) y quedaría así:
[http://educainternet.es/scorm/packages/79/index.html?questions=https://api.myjson.com/bins/mgbdu](http://educainternet.es/scorm/packages/79/index.html?questions=https://api.myjson.com/bins/mgbdu)


En las siguiente tablas se explican las diferentes opciones que pueden ser especificadas en los archivos mencionados y su configuración:


**ARCHIVO config_vars.json** (color y pull de preguntas de la aplicación)

| Key           | Descripción |
|:-------------|:-------------|
| config_ui | Archivo .json que se quiere renderizar, por ejemplo: **news.json** |
| secondarycolor | #1BB18C |

<br/>

**ARCHIVO news.json** (noticias de la webapp y parte de la UI de la misma)

Ejemplo: [https://api.myjson.com/bins/mgbdu](https://api.myjson.com/bins/mgbdu)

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

