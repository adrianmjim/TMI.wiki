# Reseña
**Emotion App** es una aplicación móvil que permite el reconocimiento de emociones utilizando la API de análisis facial SkyBiometry.        
A continuación se explicará la arquitectura, el diseño y funcionamiento de la app.


# Arquitectura
En este apartado se listan las tecnologías utilizadas en la aplicación.  
  
Emotion app está desarrollada en el lenguaje nativo de Android (Java) y su arquitectura se basa en el patrón Modelo–Vista–Modelo de Vista (_model–view–viewmodel_, MVVM por sus siglas en inglés). Adicional a este patrón se emplea el uso de LiveData, un componente de Android que facilita el manejo de los objetos y permite "observar" cualquier cambio que sufran los mismos sin crear dependencia entre ellos.
  

Para controlar los usuarios e inicio de sesión utiliza [Google SignIn](https://developers.google.com/identity/sign-in/android/), que permite un rápido y seguro sistema de registro con una cuenta de Google existente.
  

Para el manejo de los datos en tiempo real, utiliza RxJava y RxAndroid, ya que permite crear y actuar sobre los flujos de datos, simplificando la programación asíncrona, la creación de hilos y los problemas de concurrencia.

Para el consumo de servicios utiliza RetroFit, un cliente REST para Android y Java. Permite hacer diferentes peticiones (GET, POST, PUT, PATCH, DELETE, HEAD) y descargar datos de manera sencilla. Una vez descargados utilizamos GSON para el parseo de los objetos a tratar en la aplicación.

Para el uso de imagenes utiliza Glide, una librería para el manejo de imagenes que admite la obtención, decodificación y visualización de imágenes fijas de un video, imágenes y GIF animados.

Para mostrar las diferentes gráficas se utiliza MPAndroidChart, una librería que permite crear y personalizar diferentes tipos de gráficas con las que se muestrán los resultados del análisis de imagenes.

 
Para inyectar vistas y recursos se utiliza ButterKnife, libreria que permite operar con las vistas de una manera mas rápida y sencilla.
 

Para el análisis de cada imagen se utiliza la API de [SkyBiometry](https://skybiometry.com/documentation/) que utiliza diferentes algoritmos para la detección de rostros y emociones.
 
Por último se utiliza un mecanismo llamado _Interceptors_, que permite monitorear, reescribir y reintentar llamadas en tiempo de ejecución.

# Diseño y Modelado
En este apartado se listan las actividades, fragmentos y modelos utilizados en la aplicación. 
 
 1. **WelcomeActivity:** Actividad de inicio donde se muestra el login de la aplicación.
 2. **MainActivity:** Actividad principal de la aplicación que se divide en los siguientes fragmentos:
    * **firstMainFragment:** En este fragmento se muestran los botones de obtener video y el tiempo entre cada frame.
    * **loadDialogFragment:** En este fragmento se muestra la animación de carga de los resultados.
    * **secondMainFragment:** En este fragmento se muestran los resultados del análisis.

 3. **mainViewModel:**  Modelo utilizado para el MainActivity y todos sus datos relacionados.
4. **Model:** Modelo donde se encuentran todas las entidades, peticiones y computos realizados por la aplicación.

# Funcionalidades

* Grabado de video para su posterior procesamiento.

* Búsqueda de video en memoria para procesamiento.

* Selección de segundos entre frames a analizar.

* Reconocimiento de personas presentes en el video.

* Análisis de atención. (Fallo al implementar)

* Análisis de emociones: Entre ellas podemos destacar felicidad, tristeza, molestia, sorpresa, disgusto, susto y neutral.

* Información de cada frame analizado.

* Reporte final con estadísticas: Se presentan diferentes gráficas que muestran al usuario:
    - Sentimiento mas alto por cada frame seleccionado.
    - Mayor cantidad de caras con un determinado sentimiento por cada frame seleccionado.


# Instalación
 
* Se puede clonar este repositorio con el comando `git clone https://github.com/Adrianmjim/TMI.git`
* Descargar el APK de la aplicación en el siguiente [enlace](https://drive.google.com/file/d/1y2bXYIk0GPsdDqV5BaMSdeveEeCRtzdC/view).



