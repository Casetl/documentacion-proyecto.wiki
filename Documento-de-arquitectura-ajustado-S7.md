# a) Vista Funcional
![VFuncional](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98713358/593bcfa5-b0b5-4840-84b9-ad2828a59b1c)

## Detalles y Flujos de Control
![7 2FuncionalDetalles](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98713358/7321aa0c-6cc3-4dff-be25-7647f80ca070)

Como se puede observar en la imagen de los detalles de los componentes, ABC Jobs ha sido diseñado siguiendo una arquitectura de microservicios que permite un alto grado de modularidad y escalabilidad. En esta arquitectura, existen diferentes tipos de comunicaciones entre los componentes que desempeñan un papel crucial en la funcionalidad del sistema.

La comunicación entre el sistema ABC Jobs y los servicios externos se realizará a través de APIs HTTP, lo que garantiza una interacción eficiente y estandarizada con otras aplicaciones y sistemas. Esto permite que ABC Jobs se integre fácilmente con diversas fuentes de datos y servicios externos.

Por otro lado, hemos decidido retirar la cola de mensajería en los componentes "Candidatos," "Empresas" y "Evaluaciones" y ahora se comunicarán de forma sincrónica con el integrador de servicios como lo hacen los componentes de "Administrativo", "Proyectos" y "Usuarios". Cada uno de estos componentes o microservicios tendrá su propia base de datos independiente para gestionar y almacenar datos relacionados con sus responsabilidades específicas. Esta arquitectura de bases de datos independientes contribuye a la escalabilidad y aislamiento de datos, lo que es esencial para garantizar la integridad de la información y la capacidad de escalar cada componente de manera independiente.

Es importante destacar que el componente de "Emparejamiento" no contará con una base de datos propia, por tanto este microservicio depende de la información almacenada en los demás componentes que recibe a través del Orquestador por medio de una cola de mensajes para realizar sus funciones de emparejamiento de candidatos con proyectos.

Esta arquitectura de comunicación y bases de datos permite a ABC Jobs funcionar de manera eficiente, escalable y segura, cumpliendo con los atributos de calidad priorizados, como la escalabilidad, la integridad de la información y la disponibilidad del sistema. Además, la comunicación asincrónica y síncrona se utiliza estratégicamente según las necesidades de cada componente para optimizar el rendimiento y la eficacia general del sistema.

![front](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/ef9904bc-5492-4338-9135-bef060cadd52)

Tanto el componente web como la aplicación móvil de ABC Jobs se comunicarán de manera eficiente a través de APIs con el orquestador, que actuará como el punto de entrada central al sistema. Esta arquitectura basada en APIs permitirá que los usuarios interactúen de manera efectiva con la plataforma desde múltiples dispositivos y plataformas.

## Conectores con responsabilidades definidas

En la arquitectura para el sistema ABC Jobs, los conectores desempeñan un papel fundamental para permitir la comunicación y la interacción entre los diversos componentes y servicios del sistema, a continuación se describen las clase de conectores involucrados en la arquitectura propuesta: 

1. APIs de Microservicios: Cada microservicio (administrativo, proyectos, candidatos, empresas, evaluaciones, emparejamiento) debe exponer una API que permita a otros componentes interactuar con ellos. Estas APIs son esenciales para acceder a las funcionalidades y datos de cada microservicio.
2. API de Integración de servicios: El microservicio de orquestación actúa como un punto de entrada principal para la interacción con otros microservicios. Utiliza APIs para comunicarse y coordinar las operaciones entre los microservicios individuales.
3. APIs de Integración Externa: Para la comunicación con sistemas externos, como Capacitaciones, el sistema utiliza APIs para intercambiar datos y gestionar proyectos, perfiles de empleados, etc.
4. Colas de Mensajes entre el Orquestador y  Microservicios específicos : El microservicio de orquestación utiliza colas de mensajes para enviar solicitudes a los microservicios candidatos, empresas, evaluaciones, emparejamiento y recibir respuestas. Esto garantiza una comunicación confiable y permite el control de flujo entre los servicios.
5. Balanceador de Carga para Microservicios: asegura la distribución adecuada de las solicitudes entre las instancias de microservicios en diferentes zonas de disponibilidad.
6. Interfaz Web y móvil: tanto la interfaz web como móvil utilizan conectores internos para interactuar con la Api del servicio de orquestación o el balanceador de cargas. Los conectores en el código de Angular y de una app nativa Android facilitan la comunicación y presentación de datos desde los microservicios a través de la interfaz de usuario.
7. Conectores de Bases de Datos: Los microservicios y otros componentes necesitan de conectores para acceder a las bases de datos que almacenan información sobre candidatos, proyectos, empresas y otras entidades relacionadas.

# b) Vista de despliegue

En el diagrama de despliegue que se presenta a continuación, se exhibe la asignación estratégica de los diversos componentes del sistema a los nodos de ejecución correspondientes. Este diagrama proporciona una representación visual que permite entender cómo se distribuyen y ejecutan los diferentes elementos del sistema en su entorno operativo

![7 3Despliegue](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98713358/afddf919-43ce-4767-addf-31f5b17ab298)

Así mismo, el diagrama siguiente ilustra cómo se despliegan los componentes del sistema en un entorno de AWS (Amazon Web Services), empleando tecnologías que permiten adecuarse a las necesidades específicas del sistema. Este diagrama ofrece una visión  de la infraestructura en la nube utilizada, destacando cómo se han configurado los recursos en AWS para optimizar la escalabilidad, la integración de la información y la disponibilidad. 

![DespliegueF](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/4e60e90a-8794-48ee-93df-cfcd4d8923e0)


También podemos observar cómo tanto la aplicación web como la aplicación móvil se conectan a través del balanceador de carga, que se encarga de distribuir la carga entre dos zonas de disponibilidad. Cada zona de disponibilidad replica los componentes de la aplicación para garantizar la disponibilidad y redundancia del sistema. Esta arquitectura proporciona una alta disponibilidad y escalabilidad al distribuir la carga de manera equitativa y permitir la replicación de componentes en múltiples zonas de disponibilidad. De esta manera, se asegura que el sistema sea resistente a fallos y capaz de manejar un alto volumen de tráfico de usuarios."
