# Hoja de trabajo escenarios de calidad

###  **Requisito de calidad 1 - Escalabilidad** 
|**ID**|EC001|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|<p>Sistema de pruebas</p><p></p>|Se debe procesar las pruebas de manera concurrente de todos los usuarios conectados en un momento dado|<p>Sistema</p><p></p>|<p>Bajo alta demanda</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>El sistema debe poder atender pruebas de 30 usuarios concurrentes pero es posible que deba poder atender hasta 100 usuarios concurrentes.</p><p></p>|Se debe poder procesar hasta 100 pruebas de manera concurrente sin que este proceso degrade la plataforma, esto debe hacerse en menos de 1 segundo|||


###  **Requisito de calidad 2 - Escalabilidad** 
|**ID**|EC002|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|<p>Motor de emparejamiento</p><p></p>|Es necesario que el motor de emparejamiento identifique los candidatos que cumplen con las características deseadas por las empresas lo más pronto posible y en paralelo por muchas empresas sin que esto afecte el desempeño de la plataforma.|<p>Sistema</p><p></p>|<p>Bajo alta demanda</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>El nuevo sistema de gestión - ABC Jobs, debe contar un motor de emparejamiento capaza de encontrar en el menor tiempo posible los mejores candidatos para una solicitud de un cliente.</p><p></p>|Se debe poder procesar el 100% de las solicitudes de emparejamiento de distintas empresas de manera concurrente sin que este proceso degrade la plataforma, esto debe hacerse en menos de 1 minuto|||

###  **Requisito de calidad 3 - Disponibilidad** 
|**ID**|EC003|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|<p>Motor de emparejamiento</p><p></p>|Es necesario que el motor de emparejamiento identifique los candidatos que cumplen con las características deseadas por las empresas lo más pronto posible y en paralelo por muchas empresas sin que esto afecte el desempeño de la plataforma.|<p>Sistema</p><p></p>|<p>Bajo alta demanda</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>El nuevo sistema de gestión - ABC Jobs, debe contar un motor de emparejamiento capaza de encontrar en el menor tiempo posible los mejores candidatos para una solicitud de un cliente.</p><p></p>|Se debe poder procesar el 100% de las solicitudes de emparejamiento de distintas empresas de manera concurrente sin que este proceso degrade la plataforma, esto debe hacerse en menos de 1 minuto|||