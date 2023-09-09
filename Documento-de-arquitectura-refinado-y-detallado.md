# a) Vista Funcional



## Conectores con responsabilidades definidas

En la arquitectura para el sistema ABC Jobs, los conectores desempeñan un papel fundamental para permitir la comunicación y la interacción entre los diversos componentes y servicios del sistema, a continuación se describen las clase de conectores involucrados en la arquitectura propuesta: 

1. APIs de Microservicios: Cada microservicio (administrativo, proyectos, candidatos, empresas, evaluaciones, emparejamiento) debe exponer una API que permita a otros componentes interactuar con ellos. Estas APIs son esenciales para acceder a las funcionalidades y datos de cada microservicio.
2. API de Orquestación: El microservicio de orquestación actúa como un punto de entrada principal para la interacción con otros microservicios. Utiliza APIs para comunicarse y coordinar las operaciones entre los microservicios individuales.
3. APIs de Integración Externa: Para la comunicación con sistemas externos, como Capacitaciones, el sistema utiliza APIs para intercambiar datos y gestionar proyectos, perfiles de empleados, etc.
4. Colas de Mensajes entre el Orquestador y los demás Microservicios: El microservicio de orquestación utiliza colas de mensajes para enviar solicitudes a los microservicios individuales y recibir respuestas. Esto garantiza una comunicación confiable y permite el control de flujo entre los servicios.
5. Balanceador de Carga para Microservicios: asegura la distribución adecuada de las solicitudes entre las instancias de microservicios en diferentes ubicaciones geográficas.
6. Angular (Interfaz Web): Angular es un framework de desarrollo web que utiliza conectores internos para interactuar con las API de los microservicios. Los conectores en el código de Angular facilitan la comunicación y presentación de datos desde los microservicios a través de la interfaz de usuario.
7. Conectores de Bases de Datos: Los microservicios y otros componentes necesitan de conectores para acceder a las bases de datos que almacenan información sobre candidatos, proyectos, empresas y otras entidades relacionadas.


# b) Vista de despliegue



# c) Vista de Información


## Estrategia de Replicación
Con esta estrategia se busca los siguientes objetivos: 
1. Garantizar la alta disponibilidad, rendimiento y escalabilidad del sistema.
2. Proporcionar redundancia de datos para mitigar posibles fallos.
3. Distribuir de manera equitativa las solicitudes entrantes entre múltiples nodos del sistema.

Para el alcance de los objetivos anteriormente propuestos se consideraran los siguiente puntos dentro de la estrategia de replicación:  

1. Los datos que incluyen información personal, técnica y de evaluaciones, se replican en múltiples nodos geográficamente distribuidos.
2. Se implementa una estrategia de replicación activa-activa para los datos, lo que permite que todos los nodos respondan tanto a solicitudes de lectura como de escritura.
3. El balanceador de cargas se configura para distribuir de manera equitativa las solicitudes entrantes entre los nodos replicados, mejorando así el rendimiento y la disponibilidad de los datos.
4. Se utiliza información de salud del nodo para tomar decisiones de enrutamiento inteligentes y garantizar una distribución equitativa de la carga de trabajo.
5. Para reducir la latencia y mejorar el rendimiento, el balanceador de cargas utiliza el enrutamiento geográfico para dirigir a los usuarios a los nodos más cercanos a su ubicación geográfica. Esto garantiza que los usuarios tengan acceso a los datos y servicios de manera rápida y eficiente.






# d) Patrones de diseño 

## Estilo de Arquitectura: Microservicios 
* En la arquitectura de ABC Jobs, se ha adoptado el estilo de microservicios para dividir la aplicación en una colección de servicios pequeños e independientes en lugar de una única aplicación monolítica.
* Cada microservicio se enfoca en una tarea específica o un dominio del negocio, lo que permite una mayor modularidad y desacoplamiento.

Al momento de priorizar los Atributos de Calidad (ASRs) de  **Escalabilidad** e **Integridad de la Información**, podemos identificar las siguientes ventajas al utilizar el estilo arquitectónico de microservicios:

### Escalabilidad:

1. La arquitectura de microservicios de ABC Jobs permite la escalabilidad tanto horizontal como vertical. Los microservicios pueden escalarse de forma independiente según la demanda, lo que garantiza un uso eficiente de los recursos y un rendimiento óptimo.
2. La distribución geográfica de los microservicios y la capacidad de agregar nodos de servicio de manera dinámica permiten manejar un crecimiento significativo en el número de usuarios y empresas afiliadas.
3. El balanceador de cargas se utiliza para distribuir de manera equitativa las solicitudes entre los microservicios, lo que contribuye a la escalabilidad y evita la sobrecarga de un nodo específico.


### Integridad de Datos:

1. La replicación de datos se utiliza para garantizar la integridad de la información crítica. Los datos de usuarios, candidatos, proyectos y empresas se replican en múltiples nodos, lo que proporciona redundancia y previene la pérdida de datos en caso de fallos.
2. La estrategia de replicación para datos sensibles, como proyectos y empresas, garantiza que las operaciones de escritura se realicen en un nodo activo y autorizado, lo que contribuye a mantener la integridad de los datos.
3. La comunicación asincrónica a través de colas de mensajes para gestionar evaluaciones y resultados de pruebas técnicas ayuda a preservar la coherencia de los datos y a asegurar que no se produzcan pérdidas de información crítica.

### Disponibilidad:

1. La arquitectura de microservicios y la replicación de datos se combinan para proporcionar alta disponibilidad. Los microservicios se pueden escalar y desplegar independientemente, lo que reduce la posibilidad de tiempos de inactividad debido a actualizaciones o fallos en un servicio específico.
2. En caso de falla de un nodo, el balanceador de cargas redirige las solicitudes a otros nodos disponibles, lo que garantiza la continuidad del servicio y la alta disponibilidad de datos.
3. La distribución geográfica de los nodos y la replicación de datos también contribuyen a la disponibilidad global, permitiendo que los usuarios de todo el mundo accedan a datos y servicios sin interrupciones significativas.


## Tácticas de Arquitectura para ABC Jobs:

1. Replicación de Datos: La replicación de datos se utiliza para abordar la disponibilidad y la integridad de datos. Al replicar información crítica en múltiples nodos geográficamente distribuidos, se garantiza que los datos estén disponibles incluso en caso de fallos y se mejora la integridad de la información.

2. Balanceador de Cargas: El uso de un balanceador de cargas es una táctica que contribuye a la escalabilidad y la distribución equitativa de la carga de trabajo. El balanceador dirige las solicitudes entrantes a los nodos disponibles de manera uniforme, lo que mejora el rendimiento y la escalabilidad del sistema.

3. Comunicación Asincrónica con Colas de Mensajes: La comunicación asincrónica a través de colas de mensajes se utiliza para mejorar la tolerancia a fallos y la disponibilidad. Permite que los microservicios gestionen las solicitudes y los resultados de pruebas técnicas de manera eficiente, evitando bloqueos y reduciendo la latencia.


## Patrones de Arquitectura para ABC Jobs:

1. Distribución Geográfica: La distribución geográfica de los nodos y microservicios permite que los usuarios de todo el mundo accedan a los servicios de manera eficiente y mejora la disponibilidad y la latencia.

2. Modelo-Vista-Vista-Modelo (MVVM): Tanto las vistas web y móvil dentro de la arquitectura utilizan este patrón lo que permite separar la lógica de presentación de la lógica de negocio, además la estructura de MVVM facilita la mantenibilidad del sistema a medida que crece y evoluciona. Los componentes son independientes y se pueden agregar o modificar sin afectar otras partes de la aplicación.

3. Database per Service: este patrón en ABC Jobs contribuye significativamente a la escalabilidad, el aislamiento de datos y la integridad de los datos, abordando así los ASRs priorizados en el diseño del sistema. Cada servicio tiene su propia base de datos dedicada, lo que permite una gestión más eficiente, una escalabilidad independiente y un mayor control sobre la integridad de los datos.
