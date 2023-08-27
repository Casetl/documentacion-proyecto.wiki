Documento PDF:
[Hoja de trabajo.pdf](https://github.com/TheCodeTeamUni/documentacion-proyecto/files/12390718/Hoja.de.trabajo.pdf)


# OBJETIVOS

## **Objetivo de negocio 1**
|<p>Descripción del objetivo</p><p></p>|Poder aumentar la presencia de ABC Jobs en más países y convertirse en uno de los 5 proveedores de recursos más importante en Latino América |
| :-: | :- |
|Tiempo de cumplimiento|5 años|
|Mejora esperada al negocio|Ser reconocidos como una de las compañías principales en la gestión de recursos y talento a nivel Latinoamérica. |
|<p>Cómo considera que pueda afectar la arquitectura del sistema este objetivo</p><p></p><p></p><p></p><p></p><p></p>|Con el objetivo de ampliar nuestra cobertura y presencia en diversos países, es fundamental tener en cuenta que nuestro sistema debe estar disponible de manera ininterrumpida, las 24 horas del día, los 7 días de la semana, durante los 365 días del año. Dado que operamos en diferentes husos horarios, es crucial asegurar la disponibilidad constante de nuestra plataforma. Esta expansión también conlleva una mayor demanda en términos de recursos de infraestructura, ya que el aumento en nuestra cobertura y representación se traducirá en una mayor cantidad de usuarios conectados a nuestros servicios.. |


## **Objetivo de negocio 2**
|<p>Descripción del objetivo</p><p></p>|Tener más de 30,000 recursos técnicos en su base de datos a nivel mundial|
| :-: | :- |
|Tiempo de cumplimiento|2 años|
|<p>Mejora esperada al negocio</p><p></p>|Aumentar la cantidad de opciones de recursos solicitados por una compañía asociada y garantizar la disponibilidad en muchas áreas. |
|<p>Cómo considera que pueda afectar la arquitectura del sistema este objetivo</p><p></p><p></p><p></p><p></p>|Ante la perspectiva de un substancial aumento en la cantidad de recursos almacenados en nuestras bases de datos, es imperativo considerar la posibilidad de optimizar nuestra infraestructura. Además, es de máxima importancia mantener en mente que la integridad de los datos, especialmente los relacionados con los recursos gestionados por el equipo de Tecnología de la Información, es primordial para nuestro propósito.|


## **Objetivo de negocio 3**
|Descripción del objetivo|Aumentar a 500 las empresas asociadas a nivel mundial|
| :-: | :- |
|Tiempo de cumplimiento|2 años|
|<p>Mejora esperada al negocio</p><p></p>|Ampliar la cantidad de empresas asociadas no sólo fortalecería nuestra credibilidad ante los recursos, sino que también impulsaría un incremento significativo en los logros obtenidos dentro del marco de ABC Jobs.|
|<p>Cómo considera que pueda afectar la arquitectura del sistema este objetivo</p><p></p><p></p><p></p>|El aumento tanto en el número de empresas asociadas como en el registro de estas, junto con el incremento en las búsquedas de recursos, conlleva un crecimiento en la utilización de nuestros recursos de infraestructura. Este incremento también se traduce en la necesidad de fortalecer nuestros procesos para garantizar la seguridad y confiabilidad para todas las partes involucradas.|




# RESTRICCIONES

## **Restricciones de negocio**

### **Restriccion de negocio 1**
|<p>Descripción de la restricción</p><p></p>|La planeación y desarrollo de las funcionalidades mínimas del los aplicativos web y mobile deben realizarse en al menos 16 semanas|
| :-: | :- |
|Usuario que expresa esta restricción|Director de ABC |
|<p>Justificación para esta restricción</p><p></p>|Es de vital importancia no exeder el plazo de 16 semanas para crear un sistema que cumpla con funcionalidades mínimas requeridas por el negocio|
|Cómo considera que pueda afectar la arquitectura del sistema esta restricción|Debido a esta restricción es necesario realizar una buena planeación y ejecución del trabajo, además de realizar el desarrollo en frameworks que sean afines a las habilidades del equipo de trabajo.|






### **Restriccion de negocio 2**
|<p>Descripción de la restricción</p><p></p>|El número de desarrolladores que intervendrán en la planeación y desarrollo de los sistemas es de 4 personas|
| :-: | :- |
|Usuario que expresa esta restricción|Director ABC. |
|<p>Justificación para esta restricción</p><p></p>|Condición dada por el negocio. La planeación del trabajo debe ajustarse a este requerimiento.|
|Cómo considera que pueda afectar la arquitectura del sistema esta restricción|Es importante realizar una buena planeación del trabajo, así como su programación y seguimiento. Nos basaremos en las metodologías ágiles para asegurar estos aspectos|


## **Restricciones de tecnología**

### **Restricciones de tecnología 1**

|Descripción de la restricción|Todo el backend y frontend (portal web) deberán estar desplegados en la nube.|
| :-: | :- |
|Usuario que expresa esta restricción|Director de ABC|
|Justificación para esta restricción|Favorecer la disponibilidad de los productos desplegados|
|Cómo considera que pueda afectar la arquitectura del sistema esta restricción|La implementación de nuestro proyecto en la nube podría resultar en costos más elevados en comparación con un despliegue manual en nuestros recursos internos de la empresa.|


### **Restriccion de tecnología 2**
|<p>Descripción de la restricción</p><p></p>|Se debe contar con una plataforma web y una aplicación móvil, que permita a los usuarios contar con una buena experiencia y que permita la constante participación de ellos con el sistema. |
| :-: | :- |
|Usuario que expresa esta restricción|Director de ABC|
|<p>Justificación para esta restricción</p><p></p><p></p><p></p>|Esta restricción continuamente promueve la accesibilidad de nuestro sistema, asegurando que desde cualquier rincón del mundo con acceso a internet, sea posible tanto modificar como supervisar la información relacionada con nuestros procesos, ya sea desde la perspectiva de la empresa o del candidato.|
|<p>Cómo considera que pueda afectar la arquitectura del sistema esta restricción</p><p></p><p></p>|Esta restricción posiblemente se erige como una de las más cruciales y significativas al tomar decisiones arquitectónicas. Esto se debe a que debemos considerar que nuestro sistema interactúa con datos provenientes de dos tipos distintos de clientes (Web / móvil). Esto, a su vez, nos conduce a la necesidad de implementar una API accesible desde diversas plataformas, imponiéndonos la responsabilidad de garantizar una disponibilidad ininterrumpida.|


# REQUISITOS DE CALIDAD

##  **Requisito de calidad 1** 
|**ID**|EC001|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**|**Ambiente**|
|<p>Sistema de pruebas</p><p></p>|Se debe recalcular las preguntas y su nivel de adaptación.|<p>Sistema</p><p></p>|<p>En operación normal</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|Se procede a ajustar las preguntas con base en las respuestas proporcionadas por el usuario, adaptándolas al nivel parcial en curso. En otras palabras, a medida que el número de respuestas correctas aumenta, el nivel de complejidad debe incrementarse proporcionalmente.|<p>En menos de 0.5 segundos.</p><p></p>|||

##  **Requisito de calidad 2** 
|**ID**|EC002|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|Sistema de pruebas|Se debe evaluar las respuestas a las preguntas|Sistema|En operación normal|
|**Respuesta**|**Medida de la respuesta**|||
|El sistema debe evaluar las respuestas que los usuarios dieron a las preguntas de la prueba |En menos de 0.3 segundos|||

##  **Requisito de calidad 3** 
|**ID**|EC003|**Versión**|V1|
| :- | :-: | :- | :-: |
|**Fuente**|**Estímulo**|**Artefacto**||
|<p>Sistema de pruebas</p><p></p>|Se debe procesar las pruebas de manera concurrente de todos los usuarios conectados en un momento dado|<p>Sistema</p><p></p>|<p>Bajo alta demanda</p><p></p>|
|**Respuesta**|**Medida de la respuesta**|||
|<p>El sistema debe poder atender pruebas de 30 usuarios concurrentes pero es posible que deba poder atender hasta 100 usuarios concurrentes.</p><p></p>|Se debe poder procesar hasta 100 pruebas de manera concurrente sin que este proceso degrade la plataforma, esto debe hacerse en menos de 1 segundo|||



# BACKLOG DE ARQUITECTURA
https://e-porra-g28.atlassian.net/jira/software/projects/AJ/boards/3/backlog