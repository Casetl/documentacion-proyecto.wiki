A continuación se procede a documentar las pruebas de carga y pruebas End to End para la aplicación web y móbil:

![jmeter_square-svg](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98921573/f2e1dbd7-df47-4df9-a302-b6fc33a10d49)


# 1. Informe de Pruebas de Carga y Estrés en ABC Jobs con JMeter

## Introducción
Este informe documenta las pruebas de carga y estrés realizadas a la aplicación ABC Jobs utilizando la herramienta JMeter. El objetivo principal fue evaluar el rendimiento de la aplicación bajo diferentes condiciones de carga para identificar posibles cuellos de botella, errores o puntos críticos.

Se utilizó la herramienta Apache JMeter para simular usuarios virtuales que realizaron acciones típicas dentro de la aplicación, registrando métricas de rendimiento para su posterior análisis.

### Objetivos
- Evaluar el rendimiento de la aplicación ABC Jobs bajo diferentes niveles de carga debido al uso simultaneo por parte de un gran número de usuarios.
- Identificar la capacidad de la aplicación para manejar una alta carga de usuarios.
- Analizar el comportamiento de la aplicación bajo estrés y determinar su estabilidad.

## Configuración de Pruebas
### Entorno de Pruebas
- **Nombre de la aplicación:** ABC Jobs
- **Ambiente:** Producción
- **Herramienta utilizada:** JMeter
- **Versión de JMeter:** Apache JMeter 5.6.2
- **Configuración del entorno de pruebas:** 
    * Se configuraron 3 Thread Groups para realizar las pruebas a los enpoints de Empresas,  Aspirantes y Generales. En el grupo general se configuraron 200 hilos de ejecución en 40 segundos, en el de Empresas se configuraron 50 hilos de ejecución en 10 segundos y en el de Aspirantes se configuraron 150 hilos de ejecución en 30 segundos. Esto con el fin de simular ambientes de alto estrés para la aplicación.
    * Se configuraron los componentes Cache Manager en cada uno de los Thread Groups para simular el comportamiento del caché del navegador web durante las pruebas y de esa manera almacenar las respuestas de las solicitudes HTTP para reutilizarlas en solicitudes futuras, imitando así el comportamiento de un navegador que almacena en caché ciertos recursos web.
    * Se configuraron los componentes Cookie Manager que permiten la gestión automatizada de cookies, incluyendo su almacenamiento, envío y gestión durante las solicitudes HTTP realizadas por JMeter.
    * Se realizó la carga de 3 archivos planos para detallar los usuarios y contraseñas que se loguearían en cada uno de los hilos de ejecución y a partir de ellos se capturó cada uno de los tokens de los hilos y de esa manera se pudo testear los endpoints que requerían login de parte de los usuarios.

### Alcance:
Las pruebas abarcaron la ejecución de múltiples escenarios representativos de las interacciones comunes que podrían tener lugar en la aplicación, incluyendo procesos de registro, login, consultas y acciones de usuarios Aspirantes y empresas. Se evaluaron todos los endpoints construidos hasta ahora, cuyos labes se mencionan a continuación:

validate, signup, login, me, save_infopersonal, get_infopersonal, save_workexperience, get_workexperience, save_education, get_education, save_skill, get_skill,  pong, get_all_aspirants,  save_project_company,  get_projects_company, save_aspirant_to_project,  get_project_information,  search_aspirant,  search_aspirants_by_Skill,  save_interview,  get_interview,  get_interviews_company,  get_interviews_aspirant

### Escenario de Pruebas
Se crearon diferentes escenarios de pruebas para simular condiciones realistas de carga y estrés:
- **Escenario 1:** Simulación de 50 usuarios accediendo simultáneamente a la página principal.
- **Escenario 2:** Carga creciente: Aumento de usuarios hasta alcanzar 100 usuarios.
- **Escenario 3:** Estrés máximo: Generación de carga intensa con 200 usuarios simultáneos.

**Se espera que la aplicación construida no supere los 200 usuarios simultaneos en su primer año de ejecución.**

## Resultados
### Métricas Evaluadas
Durante las pruebas, se monitorearon las siguientes métricas:
- Tiempo de respuesta promedio
- Tiempo de respuesta máximo
- Desviación estandar
- Tasa de errores
- Uso de recursos del servidor (CPU, memoria, etc.)

### Gráfico de tiempos de respuesta
La gráfica que se presenta a continuación presenta los tiempos de respuesta de las solicitudes enviadas a cada uno de los endpoints. Se observa que no hay aumentos considerables en los tiempos de respuesta de ninguna de las solicitudes y que sólo algunas de ellas incrementan su tiempo de respuesta a medida que se van enviando más solicitudes. 

El endpoint que más incrementa su tiempo de respuesta es **search_aspirants_by_Skill** con un aumento de más del 70% de incremento en las solicitudes finales. Se considera que está dentro del límite superior aceptable para la mostrar la información al usuario dado que es una búsqueda de aspirantes por habilidades, sin embargo es importante validar e implementar estratégias que permitan mejorar el tiempo de respuesta.

Existen algunas peticiones que mejoran sus tiempos de respuesta debido al suso de los componentes de caché.

![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98669202/566d19fc-fca8-4ad2-83d0-83ea5cb5aa69)

### Reporte resumen
El reporte resumen muestra por cada endpoint el número de hilos enviados y se destacan las métricas de tiempo medio de respuesta, máximo tiempo de respuesta y desviación estandar. Se puede observar que el Throughgput es de aproximadamente 5.1 respuestas por segundo para todos los casos.

![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98669202/1e7bdf14-5583-4f44-839b-c39944e8adb3)


### Tasa de errores
Se adjunta la tabla de estado de cada una de las peticiones realizadas para el tercer escenario: 

Como se muestra en la siguiente figura, los endpoints iniciales presentan un buen comportamiento, sin errores; sin embargo, se presentan advertencias ("Warnings") en dos endpoints **save_aspirant_to_project y **get_interviews_aspirant** que se proceden a analizar:
![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98669202/b906ed7e-21c2-46b6-a36b-810e3d4ced03) 

Se realizaron en total 3450 peticiones para los 24 endpoints mencionados, de los cuales  presentaron fallas. Los endpoints que presentaron advertencia son get_interviews_aspirant y save_aspirant_to_project

* Para el endpoint **get_interviews_aspirant** se presentaron 150 advertencias debido a que se recibió un código **404 Not found** y no un código **200 OK** debido a que no se encontró información de entrevistas para los aspirantes. Esto implica que la solicitud se realizó exitosamente y no encontró información, **por lo tanto pueden considerarse como exitosas, y no como error**

![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98669202/3f1d83b2-30f6-4393-a49d-94953ffee79f)

* Para el endpoint **save_aspirant_to_project ** se presentaron 133 advertencias debido a que se recibió un código **400 Bad request** y no un código **201 Created** debido a que se llegó al número máximo de aspirantes que pueden estar en un proyecto. Esto implica que la solicitud se realizó exitosamente y la falla se debió a una regla de negocio, **por lo tanto pueden considerarse como exitosas, y no como error**

![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98669202/0f047f66-c784-4263-ad09-6caf45e7e51f)

**En vista del análisis anterior podemos considerar que no hubo errores o deterioro en el servicio en la ejecución de prueba para el escenario más extremo.**

### Conclusiones
- **Escenario 1:** No hubo deterioro en los tiempos de respuesta, errores o deterioro de los servicios de la aplicación
- **Escenario 2:** No se identificaron retrasos significativos ni errores a medida que se aumentaba la carga de usuarios.
- **Escenario 3:** El tiempo de respuesta se mantuvo aceptable con 200 usuarios, pero se observaron algunos incrementos en los tiempos de respuesta que aunque no afectan de manera significativa la calidad de los servicios, deben ser controladados ante escenarios de mayor carga en la aplicación. No se presentaron errores de ejecución o deterioro del servicio durante las pruebas.

## Recomendaciones y acciones siguientes
Para la salida en vivo se esperan tasas inferiores a la carga máxima que se evaluó durante estas pruebas. Sin embargo, es importante monitorear los servicios durante la salida en vivo de la aplicación para validar la cantidad de usuarios que ingresan y hacen peticiones por segundo. 

---
Fecha de realización de pruebas de carga: [2023/11/25]

![1_jr3t5yR9h8GknkvJDR4izQ](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98921573/31516b37-6265-4689-abe5-af2780189ed4)

# 2. Informe de Pruebas Automatizadas en Appium.

## Introducción.

La utilización de pruebas automatizadas mediante la herramienta Appium se convierte en un pilar esencial para la validación temprana de posibles errores dentro de nuestro sistema desarrollado en Android. Este enfoque proactivo nos permite detectar y corregir bugs de manera eficiente, asegurando así la calidad excepcional de nuestros componentes. El desarrollo y ejecución de pruebas automatizadas no solo optimiza la identificación de problemas, sino que también contribuye significativamente a la fiabilidad y robustez de nuestro sistema, garantizando una experiencia fluida para los usuarios finales. La implementación de este modelo de pruebas refleja nuestro compromiso inquebrantable con la excelencia en el desarrollo de software.

### Objetivo

La implementación de este esquema de pruebas tiene como objetivo principal asegurar una experiencia de usuario sobresaliente y facilitar un eficaz manejo de nuestro sistema. Con esta estrategia, buscamos no solo alcanzar, sino superar las expectativas de quienes utilizan nuestro producto, priorizando la calidad y la eficiencia en cada aspecto. Este enfoque riguroso de pruebas no solo fortalece la confiabilidad de nuestro sistema, sino que también respalda nuestro compromiso continuo con la mejora y la satisfacción del usuario.

## Configuración de Pruebas

-> Para la configuración de nuestro entorno de pruebas, se requirió la instalación del servidor de Appium y una herramienta de inspección que facilita el acceso a los componentes de la interfaz de usuario (UI) de la plataforma.

<img width="865" alt="Screen Shot 2023-11-26 at 1 09 59 AM" src="https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98921573/7f76eed3-46d1-4991-8848-78d3bdde7f8c">
<img width="1101" alt="Screen Shot 2023-11-26 at 1 11 04 AM" src="https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98921573/ba147619-d67b-451f-bf7f-1f5f536bdef3">

-> Es crucial destacar que, para la definición y estructuración de este esquema de pruebas, se implementó el patrón de diseño POM (Page Object Model). Este patrón, alineado con los principios SOLID, proporciona una arquitectura clara y limpia, promoviendo la máxima reutilización de código posible. La elección del POM no solo optimiza la mantenibilidad del código, sino que también facilita una gestión eficiente de los elementos de la interfaz de usuario. Al adherirse a estos principios de diseño, nuestro esquema de pruebas no solo se beneficia de una estructura sólida y modular, sino que también se alinea con las mejores prácticas de desarrollo, contribuyendo así a la sostenibilidad y calidad a largo plazo de nuestro sistema.

### Alcance:

El alcance de estas pruebas es abarcar la totalidad de las funcionalidades del sistema mediante la creación de más de 20 escenarios de prueba de tipo E2E. En este enfoque, buscamos validar los comportamientos comunes de un usuario al interactuar con nuestro sistema, lo que comúnmente conocemos como el 'happy path'. Esta estrategia nos proporciona una visión integral de aspectos generales de nuestro producto al evaluar su rendimiento en situaciones típicas. La cobertura exhaustiva de estas pruebas E2E no solo garantiza la estabilidad del sistema, sino que también nos brinda la confianza de que las funcionalidades esenciales operan de manera fluida y conforme a las expectativas del usuario.

### Escenario de Pruebas

1. Escenarios de prueba para modulo de login y creacion de usuarios
2. Escenarios de prueba que permite la validacion del proceso de perfil de usuario
3. Escenarios de prueba de registro de información para un candidato.
4. Escenarios de prueba que permiten la validacion de las opciones del perfil de empresas.

## Resultados

Se confirma que el 100% de los escenarios de prueba resultaron exitosos, cumpliendo con el propósito fundamental de validar el correcto funcionamiento de la aplicación. Este logro no solo asegura la calidad y confiabilidad del producto, sino que también demuestra la eficacia de nuestra estrategia de detección temprana de errores. Gracias a esta validación exhaustiva, pudimos identificar y solucionar cualquier inconveniente de manera oportuna, consolidando así un proceso de desarrollo ágil y orientado a la excelencia.

![Screen Shot 2023-11-26 at 1 44 33 AM](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98921573/6571264b-d401-461e-bf66-aabcf31eb41a)

### Conclusiones

1. Detección temprana de errores: Las pruebas automatizadas con Appium permiten identificar y corregir posibles errores en una fase temprana del desarrollo, evitando que estos se propaguen a etapas más avanzadas del ciclo de vida del software.

1. Mejora en la calidad del software: Al validar de manera automatizada el funcionamiento de la aplicación en diversos escenarios, se garantiza una mayor calidad del software al eliminar o reducir significativamente la posibilidad de defectos y fallos.

1. Eficiencia en el proceso de prueba: La automatización con Appium optimiza el tiempo y los recursos al ejecutar pruebas de manera rápida y repetible. Esto permite una mayor cobertura de pruebas en un tiempo más corto en comparación con pruebas manuales.

1. Reutilización de código: La implementación del patrón de diseño POM (Page Object Model) en Appium fomenta la reutilización de código, lo que conduce a un mantenimiento más sencillo y a una mayor eficiencia en el desarrollo de pruebas.

1. Cobertura exhaustiva: La capacidad de crear múltiples escenarios de prueba, como los E2E mencionados, proporciona una cobertura exhaustiva que valida no solo casos típicos sino también situaciones más complejas, garantizando la robustez del sistema.

1. Experiencia del usuario mejorada: Al asegurar el correcto funcionamiento de la aplicación a través de pruebas automatizadas, se contribuye directamente a proporcionar una experiencia de usuario más fluida y sin interrupciones.

1. Agilidad en el desarrollo: La detección y corrección temprana de errores, junto con la eficiencia de las pruebas automatizadas, contribuyen a un proceso de desarrollo más ágil, permitiendo entregas más rápidas y consistentes.

1. Confiabilidad del sistema: La ejecución regular de pruebas automatizadas con Appium aumenta la confianza en la estabilidad y confiabilidad del sistema, asegurando que las nuevas implementaciones no afecten negativamente a funcionalidades existentes.

![GitHub-Mark-ea2971cee799](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98921573/cef4d3f4-0a6c-47cf-bd70-61ee120d738b)

## Repositorio de pruebas de Appium

https://github.com/TheCodeTeamUni/appium-test-android-application

En el enlace proporcionado, puedes acceder al repositorio del proyecto que alberga las pruebas desarrolladas en Appium, con Java como lenguaje principal y una estructura basada en el patrón de diseño POM (Page Object Model). Esta configuración no solo utiliza Appium como framework de pruebas, sino que también sigue las mejores prácticas de desarrollo al adoptar el diseño modular y organizado del POM. Explorar el repositorio te brindará una visión detallada de nuestra implementación, destacando nuestra dedicación a la calidad y la eficiencia en las pruebas automatizadas para aplicaciones Android.



<img src="https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/e5502b28-3502-4ae2-a6ae-2f0eb30e726f" alt="Texto alternativo" width="200"/>

# 3. Informe de Pruebas Automatizadas en Cypress.

## Introducción.

Este informe detalla las pruebas de extremo a extremo llevadas a cabo en la aplicación ABC Jobs empleando la herramienta Cypress. El propósito principal fue evaluar el comportamiento integral de la aplicación bajo diversas situaciones y flujos de usuario, con el fin de detectar posibles fallos, vulnerabilidades y áreas críticas de mejora.

Cypress fue la herramienta principal para simular interacciones de usuario reales, ejecutando escenarios completos desde el inicio hasta la finalización de procesos clave.

## Objetivo.

El objetivo principal de estas pruebas es garantizar la robustez, estabilidad y funcionalidad completa de la aplicación ABC Jobs mediante la identificación temprana de posibles fallos o deficiencias. Se busca validar la integridad de los flujos de trabajo fundamentales, asegurando que la aplicación responda correctamente a las interacciones de usuario habituales, manteniendo un rendimiento óptimo y una experiencia consistente para el usuario final

## Configuración de Pruebas

La configuración de las pruebas se enriqueció con el uso de Faker para la generación de datos aleatorios, permitiendo la reproducción de escenarios variados y realistas dentro de ABC Jobs. Esto garantizó una cobertura más amplia al abarcar datos diversificados, lo que facilitó la identificación de posibles problemas en diferentes contextos.

Se priorizó la reproducción de los escenarios más importantes de ABC Jobs, abarcando desde las interacciones esenciales del usuario hasta los flujos críticos de la aplicación

### Alcance

El alcance de las pruebas end-to-end con Cypress abarcó múltiples aspectos cruciales de la aplicación ABC Jobs. Se focalizó en la validación exhaustiva de los flujos de trabajo principales, incluyendo el registro de usuarios, la navegación por diferentes secciones, la interacción con formularios y la realización de acciones fundamentales.

### Escenario de Pruebas

En las siguientes imágenes  se presentan todos casos de prueba realizados en los tres sprint buscando con ello cubrir la mayor cantidad de funcionalidades de ABC Jobs
- Sprint 1
![S1](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/56071a8f-14b4-43e4-a1b3-675178e0633c)
- Sprint 2
![S2](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/d5474df4-9240-4fa0-a704-6c276cca8161)
- Sprint 3
![S3](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/6899569d-c487-4895-9597-388316c73df3)

## Resultados

1. Validación de Funcionalidad: La ejecución exitosa de las pruebas end-to-end indica que los flujos principales de la aplicación ABC Jobs funcionan según lo previsto.
1. Estabilidad Básica: A pesar de centrarse en la aprobación de las pruebas, se puede inferir que la estabilidad de la aplicación es aceptable bajo las condiciones y escenarios probados.
1. Cobertura de Escenarios Clave: Al superar las pruebas, se sugiere que los escenarios críticos probados están bien configurados y responden de manera adecuada a las acciones simuladas.
1. Confiabilidad Inicial: Aunque la evaluación se limitó a la aprobación de las pruebas, sugiere que la aplicación tiene una confiabilidad inicial en términos de funcionalidad y respuesta ante las interacciones del usuario simulado.
1. Necesidad de Análisis Adicional: A pesar del éxito, es importante recordar que la simple aprobación de pruebas no proporciona una imagen completa. Un análisis más profundo puede revelar oportunidades de mejora o áreas que requieren mayor atención.

## Repositorio de pruebas Cypress

https://github.com/TheCodeTeamUni/frontend-proyecto

