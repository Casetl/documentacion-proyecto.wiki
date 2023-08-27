
![frameworks](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/0a68b73e-aa43-4bc0-b7bc-c21996fdd0ff)


## ****a. Framework para pruebas****
Para implementar esta estrategia de pruebas, hemos seleccionado cuidadosamente un conjunto de herramientas que desempeñarán un papel fundamental en cada fase del proceso:
- **QALity**: Utilizaremos esta plataforma como repositorio central para documentar todos los escenarios de prueba que se desarrollen. Para lograrlo, hemos definido una plantilla en lenguaje Gherkin, que permitirá una descripción estructurada y legible de los casos de prueba, esta herramienta es una extensión de Jira y está integrada dentro del proyecto principal.
- **Faker**: Esta herramienta desempeñará un papel esencial en la fase de pruebas unitarias. Nos proporcionará la capacidad de generar datos simulados que serán utilizados para evaluar diferentes aspectos del sistema de manera controlada y eficiente.
- **Unittest (Python)**: En esta fase, emplearemos Unittest, una herramienta en Python, para llevar a cabo las pruebas unitarias. Además de ejecutar las pruebas, generará informes detallados sobre los resultados obtenidos durante la ejecución del conjunto de pruebas previamente definido.
- **Appium**: Para las pruebas automatizadas de la interfaz de usuario en las aplicaciones móviles desarrolladas por el equipo, haremos uso de Appium. Esta herramienta nos brindará la capacidad de simular acciones de usuarios y evaluar la funcionalidad de manera automatizada.
- **Selenium WebDriver**: En el caso de las pruebas de interfaz de usuario para la plataforma web, aprovecharemos Selenium WebDriver. Esta herramienta permitirá la automatización de las interacciones en la interfaz de usuario, lo que facilitará la detección de problemas y la validación de la funcionalidad en diferentes navegadores.
- **JMeter**: Para la validación de la disponibilidad del sistema en situaciones de alta carga, confiaremos en JMeter. Esta herramienta nos asistirá en la realización de pruebas de estrés, donde someteremos la plataforma a condiciones extremas para evaluar su rendimiento y capacidad de respuesta.
## b. Framework para el componente web, alineado con test e internacionalización

- **Angular**: Hemos elegido Angular como el framework principal para el desarrollo de la interfaz web. Angular ofrece una robusta estructura de trabajo que nos permitirá crear una interfaz web moderna y receptiva. A través de su conjunto de herramientas y componentes, podremos agilizar el desarrollo y mantener altos estándares de calidad en cada etapa del proceso. Además, nos permite implementar pruebas exhaustivas para asegurarnos de que nuestra aplicación funcione de manera confiable en diversas situaciones.

La internacionalización es un aspecto fundamental de nuestro enfoque y Angular nos brinda amplias capacidades para lograrlo. Podremos adaptar nuestra interfaz a diferentes idiomas y regiones, garantizando que los usuarios de todo el mundo tengan una experiencia fluida y relevante.


## c. Framework para el componente móvil, alineado con test e internacionalización
- **ADB**: El ADB se corresponde con las siglas Android Debug Bridge. Como su propio nombre indica, es una herramienta mediante la cual la consola de comandos de nuestro PC hará de puente entre este y el teléfono. Gracias a ella, podemos enviar órdenes al smartphone, así como cargar archivos entre una y otra plataforma. Para empezar a trabajar con ADB es necesario activar la Depuración USB. Ve a Ajustes y Acerca del teléfono. Busca el Número de compilación, y pulsa siete veces sobre él. Una vez hayas hecho esto verás las opciones de desarrollo, donde se encuentra la Depuración USB.
- **Kotlin**: Es un lenguaje de programación de código abierto creado por JetBrains que se ha popularizado gracias a que se puede utilizar para programar aplicaciones Android.
Este lenguaje es de tipado estático, ya que se puede desarrollar sobre JVM o JavaScript; o desde hace unos meses, incluso sin necesidad de ninguna de ellas, ya que paralelamente se está desarrollando en nativo con LLVM. Gracias a eso, es totalmente interoperable con código Java, lo que permite migrar de una forma gradual nuestros proyectos.
## d. Se define el ambiente cloud para backend, herramientas para test

- **Python**: Para el desarrollo del backend usaremos  Python el cual es un lenguaje de programación ampliamente utilizado en las aplicaciones web, el desarrollo de software, la ciencia de datos y el machine learning (ML), Python es eficiente y además puede ejecutarse en muchas plataformas diferentes.

- **Flask**: Para el desarrollo del backend, hemos optado por utilizar Flask, un microframework de Python conocido por su flexibilidad y eficiencia en la creación de aplicaciones web. Flask nos brinda la capacidad de construir de manera ágil y modular, lo que nos permitirá implementar nuestras funcionalidades de manera efectiva y mantener un código limpio y estructurado.

- **AWS:** En cuanto al despliegue de nuestras aplicaciones, hemos decidido utilizar Amazon Web Services (AWS) debido a su escalabilidad y confiabilidad.

- **Postman**: Postman es una herramienta muy útil para probar y documentar APIs. Nos permitirá enviar solicitudes HTTP a nuestro backend, probar diferentes rutas y métodos, así como validar las respuestas recibidas. También facilita la automatización de pruebas de integración y la creación de colecciones de pruebas.

- **Postgres**: Para el sistema de base de datos usaremos Postgres el cual es un sistema de gestión de bases de datos y de código abierto.

## e. Ambientes
Para el desarrollo del en código se planea trabajar con un ambiente de producción y un ambiente de desarrollo, para lo cual lo cual, se hará uso del flujo de trabajo Gitflow, que contiene una rama Main, una de Develop, unas ramas de Feature, y otras ramas para Hotfixes y Bugfixes


![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98669202/ba394454-1801-4b93-9c15-f9b1d232ab19)
