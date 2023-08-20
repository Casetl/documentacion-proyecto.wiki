#  **Requisito de calidad 1** 
|**ID**|EC001|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|<p>Sistema de pruebas</p><p></p>|Se debe recalcular las preguntas y su nivel de adaptación.|<p>Sistema</p><p></p>|<p>En operación normal</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|Se procede a ajustar las preguntas con base en las respuestas proporcionadas por el usuario, adaptándolas al nivel parcial en curso. En otras palabras, a medida que el número de respuestas correctas aumenta, el nivel de complejidad debe incrementarse proporcionalmente.|<p>En menos de 0.5 segundos.</p><p></p>|||

#  **Requisito de calidad 2** 
|**ID**|EC002|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|Sistema de pruebas|Se debe evaluar las respuestas a las preguntas|Sistema|En operación normal|
|**Respuesta**|**Medida de la respuesta**|||
|El sistema debe evaluar las respuestas que los usuarios dieron a las preguntas de la prueba |En menos de 0.3 segundos|||

#  **Requisito de calidad 3** 
|**ID**|EC003|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|<p>Sistema de pruebas</p><p></p>|Se debe procesar las pruebas de manera concurrente de todos los usuarios conectados en un momento dado|<p>Sistema</p><p></p>|<p>Bajo alta demanda</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>El sistema debe poder atender pruebas de 30 usuarios concurrentes pero es posible que deba poder atender hasta 100 usuarios concurrentes.</p><p></p>|Se debe poder procesar hasta 100 pruebas de manera concurrente sin que este proceso degrade la plataforma, esto debe hacerse en menos de 1 segundo|||

