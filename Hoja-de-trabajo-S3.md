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
|<p>Registro de empresas</p><p></p>|Se requiere que las empresas se puedan registrar en la plataforma de ABC Job's en cualquier momento y desde cualquier lugar del mundo|<p>Sistema</p><p></p>|<p>En operación normal</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>Las empresas se registrarán en el portal e indicarán información que permita determinar el tipo de empresa, las verticales de negocio a las que pertenece y su localización o localizaciones geográficas.</p><p></p>|Se debe poder procesar el 100% de las solicitudes en cualquier horario y desde cualquier localización que cuente con conexión a internet, esto debe hacerse en menos de 1 minuto|||

###  **Requisito de calidad 4 - Disponibilidad** 
|**ID**|EC004|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|<p>Sistema de pruebas</p><p></p>|Es crucial que el sistema esté siempre disponible cada vez que un candidato comience su proceso de pruebas técnicas, asegurando así que su progreso y respuestas no se pierdan en ningún momento.|<p>Sistema</p><p></p>|<p>En operación normal</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>Los candidatos deben tener a sus disposicion en cualquier momento la prueba tecnica asignada por la empresa y con el objetivo de que sea resuelta en el tiempo dado por la compañia.</p><p></p>|Se debe poder mantener disponible la plataforma 24/7/364 debido a que las pruebas deben estar disponibles siempre.|||