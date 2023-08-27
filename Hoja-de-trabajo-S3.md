# Hoja de trabajo escenarios de calidad

###  **Requisito de calidad 1 - Escalabilidad** 
|**ID**|EC001|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|<p>Usuario Empresa</p><p></p>|Opcion para procesar las pruebas realizadas por los candidatos|<p>Sistema</p><p></p>|<p>Bajo alta demanda</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>El sistema debe procesar todas las pruebas que esten pendientes por procesar y mostrar un resultado de cada una de ellas</p><p></p>|Se debe poder procesar hasta 100 pruebas de manera concurrente sin que este proceso degrade la plataforma, esto debe hacerse en menos de 1 segundo|||


###  **Requisito de calidad 2 - Escalabilidad** 
|**ID**|EC002|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|<p>Usuario Empresa</p><p></p>|Opcion que permite emparejar candidatos con las caracteristicas solicitadas por las empresas.|<p>Sistema</p><p></p>|<p>Bajo alta demanda</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>Se debe generar un reporte con los candidatos acordes a la descripción solicitada por la empresa.</p><p></p>|Se debe poder procesar el 99.9% de las solicitudes de emparejamiento de distintas empresas de manera concurrente sin que este proceso degrade la plataforma, esto debe hacerse en menos de 1 minuto|||

###  **Requisito de calidad 3 - Disponibilidad** 
|**ID**|EC003|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|<p>Usuarios Empresa</p><p></p>|Opcion que permite registrar los datos de una empresa|<p>Sistema</p><p></p>|<p>En operación normal</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>Las empresas se registrarán en el portal e indicarán información que permita determinar el tipo de empresa, las verticales de negocio a las que pertenece y su localización o localizaciones geográficas.</p><p></p>|Se debe poder procesar el 99.9% de las solicitudes en cualquier horario y desde cualquier localización que cuente con conexión a internet, esto debe hacerse en menos de 1 minuto|||

###  **Requisito de calidad 4 - Disponibilidad** 
|**ID**|EC004|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|<p>Candidatos</p><p></p>|Esta opción le permite a un candidato realizar una prueba técnica.|<p>Sistema</p><p></p>|<p>En operación normal</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>Los candidatos deben tener a sus disposicion en cualquier momento la prueba técnica asignada por la empresa y con el objetivo de que sea resuelta en el tiempo dado por la compañia.</p><p></p>|Se debe poder mantener disponible la plataforma 24/7/364 debido a que las pruebas deben estar disponibles siempre en un 99.9% de las veces.|||


###  **Requisito de calidad 5 - Confidencialidad** 
|**ID**|EC005|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|Personal autorizado de ABC para consultar pruebas |Intento de acceso a pruebas técnicas y psicológicas|Módulo de evaluación|Sistema en operación normal|
|**Respuesta**|**Medida de la respuesta**|||
| El sistema permite el acceso solo a las personas autorizadas de ABC y deniega el acceso a otros usuarios.|La cantidad de accesos no autorizados no excede el 0.001% |||

###  **Requisito de calidad 6 - Confidencialidad** 
|**ID**|EC006|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|Cliente| Intento de acceso a la información de los recursos del proyecto.|Módulo de gestión del proyecto|Sistema en funcionamiento con usuarios del equipo y cliente|
|**Respuesta**|**Medida de la respuesta**|||
|El sistema permite el acceso solo a los usuarios autorizados del cliente y deniega el acceso a quien no esté autorizado|La cantidad de acceso a la información del equipo por parte de usuarios no autorizados no excede el 0.001%|||

###  **Requisito de calidad 7 - Integridad** 
|**ID**|EC007|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|Usuario con acceso no autorizado|Intenta acceder a una funcionalidad restringida|Sistema de gestión de usuarios y permisos|Sistema en funcionamiento con autenticación y autorización implementadas.|
|**Respuesta**|**Medida de la respuesta**|||
|El sistema deniega el acceso y muestra un mensaje de error|El usuario no autorizado no puede ingresar el 99.999% de las veces|||

###  **Requisito de calidad 8 - Integridad** 
|**ID**|EC008|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|Candidato|Ingresa un valor que no cumple con el formato esperado en una evaluación de habilidades|Módulo de evaluación|Sistema en operación normal con formularios de entrada de datos|
|**Respuesta**|**Medida de la respuesta**|||
|El sistema muestra un mensaje de error indicando que el formato es incorrecto|La cantidad de datos que se ingresan con formato incorrecto no debe exeder el 0.001%|||

###  **Requisito de calidad 9 - Facilidad de modificación** 
|**ID**|EC009|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|Dirección de contratación|Agregar o modificar diferentes regulaciones laborales a las empresas con las que se contrata |Módulo de contratación|Sistema en operación normal|
|**Respuesta**|**Medida de la respuesta**|||
|Se agrega o modifica los diferentes tipos de regulaciones laborales a las empresas|La agregación o modificación de los regulaciones laborales no debe tomar más de 30 minutos|||

###  **Requisito de calidad 10 - Facilidad de modificación** 
|**ID**|EC0010|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|Dirección de selección y contratación|Agregar nuevos tipos de evaluaciones|Módulo de evaluación|Sistema en operación normal|
|**Respuesta**|**Medida de la respuesta**|||
|Se agrega o modifica los nuevos tipos de evaluaciones |La agregación o modificación no debe tomar más de 1 hora|||