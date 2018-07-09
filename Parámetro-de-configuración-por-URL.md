El archivo **.json** que proporciona el pull de preguntas que hace la aplicación se puede cambiar directamente por URL pasándo un parámetro con la dirección del JSON de configuración. 
Si generamos un nuevo JSON con un array de preguntas ([siguiendo la estructura presentada en esta documentación](https://github.com/ging/true_false_game_react/wiki/JSON-de-configuraci%C3%B3n-de-contenidos)) y lo subimos a un servicio como [http://myjson.com/](http://myjson.com/) se lo podemos pasar por URL a nuestra app con un parámetro especial que se llame "questions" (si la aplicación lo permite, ya que es una funcionalidad configurable a nivel de app). 

Un ejemplo de esto sería nuestra app:
[http://educainternet.es/scorm/packages/79/index.html](http://educainternet.es/scorm/packages/79/index.html)

Que se podría personalizar con el JSON siguiente: [https://api.myjson.com/bins/1beeyi](https://api.myjson.com/bins/1beeyi) y quedaría así:

[http://educainternet.es/scorm/packages/79/index.html?questions=https://api.myjson.com/bins/1beeyi](http://educainternet.es/scorm/packages/79/index.html?questions=https://api.myjson.com/bins/1beeyi)
