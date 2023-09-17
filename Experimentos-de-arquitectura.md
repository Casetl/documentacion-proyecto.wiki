## a) Avance en la ejecución de los experimentos
Primero vamos a recapitular el experimento que tenemos planteado:  
![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98713358/bddd2be2-1447-48d6-b747-896b468b4790)

Este experimento tiene como foco validar la siguiente parte de la arquitectura propuesta:  
![image](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98713358/a3a8228f-5096-4742-a967-e6267dccf5db)
![ABCJobs-ColaMensajes](https://github.com/TheCodeTeamUni/documentacion-proyecto/assets/98713358/a4fbe960-b3bc-401f-90e9-83116cd1e3ab)

Este punto en especificó, se encarga de recibir las solicitudes de creación de los candidatos en la plataforma de ABC Jobs, ponerlos en una cola y posteriormente crearlos, añadiendo su registro en la base de datos.

En el siguiente video, se explica el avance de la ejecución del experimento:


## b) Avance del análisis de resultados y justificación de las decisiones de diseño frente a los ASR
Como se ha explicado en el video anterior, esta semana nos hemos dedicado la mayor parte del tiempo en el aprovisionamiento, codificación y despliegue de los elementos necesarios para la ejecución del experimento, por lo cual aún no tenemos resultados concretos del experimento. Pero vamos a hablar a hablar sobre algunos puntos que creemos relevantes al momento de realizar el refinamiento de la arquitectura propuesta:  
* Hemos identificado que utilizar una cola de tareas en el registro de usuarios, no es lo más ideal. Puesto que usar colas es más factible para procesos asíncronos, más no para un proceso sincrónico como lo es un registro, debido a que el resultado de dicho registro, no es inmediato y esto puede ocasionar inconformidades con los usuarios, por esta razón, y con resultados del experimento obtenidos en la próxima semana, evaluaremos si es o no conveniente utilizar estás colas.
* Para el proceso de leer los mensaje, nos ha tomado un tiempo razonable encontrar la forma de realizarlo, debido a que se necesita algún "disparador" que los lea y los procese. Por esta razón se decidió utilizar el servicio de "AWS Lambda" que es un servicio informático sin servidor y basado en eventos, en el cual no tenemos demasiados conocimientos al respecto y debemos investigar un poco más para poderlos usar de forma adecuada.
* El usar una cola de mensajería nos ayudaría a mejorar de forma considerable la disponibilidad del sistema
  