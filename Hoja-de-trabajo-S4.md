# a) Modelos de Arquitectura
## Vista Funcional - Modelo de Componentes 
![Componentes](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/76d1a742-66ff-47be-9906-58e5c66ec9af)


## Vista de Despliegue - Modelo de Despliegue
![Despliegue](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/9065ba58-6077-4ed6-bf91-beee96917991)


## Vista de Información - Vista de Clases

# b) Diseño detallado de Arquitectura 

En la arquitectura del sistema ABC Jobs se opto por el uso del Estilo de Arquitectura basado en microservicios, el uso de este estilo es apropiado y respalda los atributos de calidad elegidos escalabilidad, integridad de la información y disponibilidad en el sistema, a continuación se detalla el diseño de arquitectura y se razona sobre el uso de las diferentes taciticas y patrones elegidos. 


![1 frontend](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/8781772f-381e-46c7-a0e1-e6ae5c62c123)

Al elegir el framework Web Angular para el desarrollo de la interfaz web trabajamos bajo  el patrón de arquitectura MVVM (Model-View-ViewModel), que ofrece varios beneficios para el sistema tales como: 

1. Separación de Responsabilidades: El patrón MVVM promueve una clara separación de responsabilidades en la aplicación, lo que facilita la gestión y el mantenimiento del código. Esto es beneficioso para un sistema complejo como el que se propone, ya que permite dividir la lógica de la interfaz de usuario (UI) de la lógica de negocio y el acceso a los datos.
2. Mantenibilidad: La estructura de MVVM facilita la mantenibilidad del sistema a medida que crece y evoluciona. Los componentes son independientes y se pueden agregar o modificar sin afectar otras partes de la aplicación, siempre que la interfaz (contrato) entre el ViewModel y la vista se mantenga.

Así mismo se usará la táctica de autoscaling, lo que significa que cada microservicio puede escalar de forma independiente según la demanda. Esto es fundamental para mantener un alto rendimiento y disponibilidad en momentos de carga pico, ya que solo los microservicios que lo necesiten se escalan, reduciendo el desperdicio de recursos.


![3](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/8bc54d4c-75f9-44cc-8720-742a82896c50)

La interacción con otros sistemas es  fundamental para el éxito y la eficacia de ABC Jobs al enriquecer la funcionalidad, asegurar el cumplimiento de regulaciones, mejorar la calidad de los servicios y facilitar la expansión global.  Estas interacciones buscan  aprovechar recursos y datos disponibles en otros sistemas para lograr los objetivos del negocio de manera más efectiva.

![4](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/43f4aa26-fa8f-4613-80b9-d8d1597ce51c)

Se hará uso de colas de mensajes con el fin de priorizar los atributos de calidad de la siguiente forma: 

1. Integridad de la Información: El uso de colas de mensajes entre el sistema de integración  y los microservicios de candidatos, empresas y evaluaciones puede ayudar a garantizar que los mensajes se procesen de manera ordenada y confiable. Esto es esencial para mantener la integridad de la información, especialmente en operaciones críticas.
2. Escalabilidad: Las colas de mensajes permiten desacoplar la recepción y el procesamiento de mensajes, lo que facilita la escalabilidad de los servicios de manera independiente. Esto garantiza que los microservicios puedan manejar un alto volumen de solicitudes sin perder mensajes o datos.


![5](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98656871/88a4fb5e-15ad-4d57-8184-56cf12d08938)

Los microservicios tienen su propia base de datos o almacén de datos, lo que garantiza la integridad de la información. Cada microservicio es responsable de sus propios datos, lo que facilita el control y la garantía de la integridad de los mismos.