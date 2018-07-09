El archivo **news.json** que proporciona el pull de preguntas que hace la aplicación se puede cambiar directamente por URL pasándo un parámetro con la dirección del JSON de configuración. Si generamos un nuevo JSON con un array de preguntas (siguiendo la estructura presentada en esta documentación) y lo subimos a un servicio como [http://myjson.com/](http://myjson.com/) se lo podemos pasar por URL a nuestra app con un parámetro especial que se llame "questions". Un ejemplo de esto sería nuestra app:
[http://educainternet.es/scorm/packages/79/index.html](http://educainternet.es/scorm/packages/79/index.html)
Que se podría personalizar con el JSON siguiente: [https://api.myjson.com/bins/mgbdu](https://api.myjson.com/bins/mgbdu) y quedaría así:
[http://educainternet.es/scorm/packages/79/index.html?questions=https://api.myjson.com/bins/mgbdu](http://educainternet.es/scorm/packages/79/index.html?questions=https://api.myjson.com/bins/mgbdu)

