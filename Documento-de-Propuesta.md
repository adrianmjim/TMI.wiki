# Grupo 3 
- Javier Antón Alonso.

- Gonzalo Machado Salazar.

- Adrián Martínez Jiménez.

# Análisis de emociones App
## Propuesta de proyecto

### 1. Motivación del proyecto

Mediante el uso de la cámara del teléfono móvil o a través de archivos de video se pueden obtener datos de cómo ha transcurrido la conversación. Estos pueden ser mostrados al usuario para multitud de usos.Una parte esencial de los seres humanos son las emociones. La manera en que percibimos a otras personas se ve reflejado en nuestras acciones y en nuestro estado de ánimo, haciéndose patente en los músculos faciales , de los cuales según cuales se contraigan o no podemos estar representando una emoción u otra.
No obstante es importante tomar en consideración que cuando hablamos de emociones, debemos tener en cuenta que es complejo hablar de ellas solo desde la perspectiva de la expresión facial, ya que esta no necesariamente refleja la “verdad emocional”, nos podemos autoengañar y simular expresiones faciales y  por tanto fingir emociones, recordando que hay múltiples factores y condicionantes que modulan estas expresiones.

Nos podemos encontrar multitud de situaciones donde se necesita de un análisis emocional de una conversación, de las expresiones de una persona que esté a punto de cometer un delito , o del éxito que está teniendo un programa televisivo o una película sobre los espectadores,así como otras interacciones del día a día. Gracias a las tecnologías en reconocimiento facial y la potencia de los dispositivos móviles, es posible realizar estos análisis de una manera sencilla. La aplicación de estas tecnologías puede extenderse desde una simple ponencia en un aula de clases a una entrevista de trabajo, a incluso aprender de nuestras emociones para en un futuro humanizar a los robots y que puedan comprender expresiones faciales no verbales como por ejemplo una sonrisa. 

### 2. Descripción

El desarrollo consistirá en una aplicación Android que conectará con un servicio REST de reconocimiento de emociones para el procesamiento de las imágenes. Mediante una API de reconocimiento facial, la aplicación permitirá identificar y analizar en tiempo real, el estado de ánimo y nivel de atención de las personas presentes a través de un video o cámara del móvil.

#### a. Funcionalidades

- Grabado de video para su posterior procesamiento:
		La aplicación Android deberá activar la cámara del dispositivo android en el que se encuentre y procederá a realizar una grabación de la situación que el usuario quiera analizar. Es de destacar  que a medida que el video sea de mayor tiempo de duración más costoso en tiempo y recursos será, dado que el procesado se realizará sobre cada uno de los frames en que se subdivide el video.

- Búsqueda de video en memoria para procesamiento:
		La aplicación permitirá cargar videos almacenados en el móvil que hayan sido grabados previamente.
		
- Reconocimiento de personas presentes en el video.
		La aplicación reconocerá los rostros de las personas en el video señalandolos con un recuadro.

- Análisis de atención.
		La aplicación detectará si el ángulo de las miradas corresponde con la el foco de atención del momento. 

- Análisis de emociones.
		La aplicación detectará las emociones básicas en el rostro de las personas.

- Reporte final con estadísticas.
		La aplicación generará un reporte final englobando la información captada de las diferentes personas.

#### b. Tecnologías

- Android Studio como IDE
- Android Jetpack para la construcción de la aplicación y su arquitectura
- Retrofit como client REST

Después del periodo de análisis llevado a cabo a las diferentes opciones que aporta el mercado:
- Amazon Rekognition API https://aws.amazon.com/es/rekognition/
- Face++ Recognition SDK https://www.faceplusplus.com/face-landmark-sdk/
- Google Cloud Vision https://cloud.google.com/vision/?hl=es
- Microsoft Emotion API https://azure.microsoft.com/es-es/services/cognitive-services/face/
- Facial Emotion Detection https://www.paralleldots.com/facial-emotion

Consideramos que debido a la falta de precisión de las tecnologías existentes y a nuestros limitados recursos la mejor opción para abordar el proyecto es la de Microsoft Emotion API. Nuestro proyecto se verá limitado por nuestros recursos y la potencia de esta API. Por lo que se plantea un desarrollo sencillo y muy acotado pero eficaz. Pudiéndose ampliar progresivamente su dificultad y envergadura según avance el proyecto.	

La API es capaz de detectar una o varias caras en una imagen y los señala con rectángulos el lugar donde se encuentran las caras, adicionalmente puede detectar características faciales como: edad, emoción, sexo, postura, sonrisa utilizando un conjunto de 27 puntos de referencia para cada cara de la imagen.

Las emociones a detectar por la aplicación serán ira, desprecio, disgusto, miedo, felicidad, neutral, tristeza o sorpresa. Se entiende que estas emociones pueden compartirse entre culturas y a nivel universal con expresiones faciales determinadas.

### 3. Planificación

#### a. Hitos

- Hito 1: Propuesta de Proyecto.
    * Lluvia de ideas para posibles proyectos.
    * Investigación de proyectos similares existentes.
    * Investigación de tecnologías a utilizar. 
    * Análisis de las diferentes APIs de reconocimiento de imágenes
- Hito 2: Desarrollo de Fase 1 – Prototipo y Presentación.
    * Diseño e implementación de la aplicación Android.
    * Integración de la API con la aplicación.
    * Pruebas iniciales de reconocimiento.
    * Diseño de reporte final. 

#### b. Fecha de actividades
![](http://i65.tinypic.com/2qb65vp.png)

***

![](http://i67.tinypic.com/fkctjo.png)

#### c. Riesgos

A continuación aparecen citados y explicados los riesgos que hemos tomado en cuenta a la hora de realizar este proyecto. Para facilitar su entendimiento las siguientes tablas ordenan de menor a mayor el criterio seguido para evaluar dichos riesgos.

1-Catástrofe Natural
- a-Probabilidad: Muy bajo.
- b-Consecuencias: Catastróficas, produciéndose la cancelación del proyecto por un tiempo indefinido.

2-Accidente/Baja personal
- a-Probabilidad: Baja.
- b-Consecuencias: Seria, se produciría un cambio en la planificación temporal interna.

3-Cambios en el proyecto/requisitos
- a-Probabilidad: Media.
- b-Consecuencias: Menor, se produciría un reajuste de la planificación.

4-Modificación del alcance del proyecto
- a-Probabilidad: Baja.
- b-Consecuencias: Crítica, conllevaría empezar casi desde 0 la gestión del proyecto y su desarrollo.

5-Alcance del proyecto poco claro
- a-Probabilidad: Baja.
- b-Consecuencias: Seria, implicaría cambios serios en la gestión del proyecto y su desarrollo.

6-Pérdida de datos
- a-Probabilidad: Baja.
- b-Consecuencias: Catastrófica, conllevaría empezar el proyecto de 0.

7-Planificación no ajustada a la realidad
- a-Probabilidad: Baja.
- b-Consecuencias: Seria, cambio en la planificación y costes del proyecto.

8-Mala comunicación de equipo de proyecto
- a-Probabilidad: Baja.
- b-Consecuencias: Seria, pérdida de datos, retrasos, etc.

9-Falta de compromiso del personal
- a-Probabilidad: Muy baja.
- b-Consecuencias: Seria, cambios en planificación, retrasos.
	

10-Documentación del proceso desactualizada
- a-Probabilidad: Alta.
- b-Consecuencias: Menor, rehacer algo ya hecho, retraso mínimo.


11-Aumento de presupuesto
- a-Probabilidad: Media.
- b-Consecuencias: Seria, el equipo de desarrollo dispone de recursos limitados.


12-Baja cualificación, preparación personal
- a-Probabilidad: Muy baja.
- b-Consecuencias: Seria, implicaría cambiar la gestión del proyecto o invertir tiempo en controlar ese entorno.

### 4. Referencias

Amazon Rekognition API
https://aws.amazon.com/es/rekognition/

Face++ API
https://www.faceplusplus.com/

Facial Emotion Detection
https://www.paralleldots.com/facial-emotion

Google Cloud Vision
https://cloud.google.com/vision/?hl=es

Microsoft Emotion API
https://azure.microsoft.com/es-es/services/cognitive-services/face/
