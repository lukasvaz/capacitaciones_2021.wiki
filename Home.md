Welcome to the capacitaciones_2021 wiki!
# Bitácora semanal 1 : Creación de mapa propio
El desafío realizado esta semana fue la creación de un mapa propio, el cual debía de contener como mínimo 1 objeto de adorno, 8 patos en diferentes 
posiciones y una baldosa de pasto. El cumplimiento de los requisitos mínimos no representó una gran dificultad , puesto que la presentación/guía expuesta 
en la capacitación fue de bastante ayuda, además que el código de los mapas de ejemplo fueron bastante auto explicativos por lo que correspondieron a un 
buen acercamiento para poder enfrentar el desafío. 
Algo que representó una mayor dificultad fue entender la orientación de los objetos dentro del mapa, puesto que el punto de partida del observador no 
necesariamente es desde el (0,0), sin embargo, a medida que se instalaban puntos de referencia en el mapa y con la vista superior de este ,fue mucho más 
fácil entender su orientación. 

Un aspecto por mejorar (que no corresponde a los requisitos mínimos) es la introducción de objetos y texturas ajenas a las predeterminadas, ya que al 
introducir objetos de diferentes tamaños y extensión el programa disparaba un error.
A partir del cumplimiento de este desafío fue posible lograr un primer acercamiento con el Gym-Duckiebot el cual será fundamental a lo largo de este 
proceso. Por otra parte se logró el entendimiento del funcionamiento interno de los diversos mapas ya contenidos en el archivo (existencia de tiles, meshes, arrays que determinan la posición en el mapa, etc) pudiendo lograr una extensión a la creación de mapas propios que cumplan con ciertos requisitos específicos para futuras pruebas .


# Bitácora semanal 2 : Agregando movimientos al Duckiebot

 El desafío de esta semana correspondía a  la creación de un repositorio en github el cual será de utilidad para el resto de las capacitaciones, además de  aprender cómo ir subiendo nuestras actualizaciones al repositorio (utilizando comandos add, commit y push). Por otro lado, se trabajo en el archivo  mov_duckiebot.py  en el cual se aprendió cómo controlar los movimientos del duckiebot. Lo más desafiante fue entender el proceso de cómo funciona github y para qué sirve cada comando, sin embargo fue fácil  de lograr una vez se revisó nuevamente la capacitación semanal. Por otro lado  controlar el duckiebot  fue bastante intuitivo y muy fácil de implementar una vez se fueron entendiendo los parámetros asociados a los movimientos, pudiendo lograr que se mueva hacia adelante , hacia la derecha , hacia la izquierda , en reversa  y girar en su propio eje en ambos sentidos , también se logró que se moviera a diferentes velocidades. Una concepto a mejorar es lograr que el duckiebot detecte  dos teclas a la vez para así moverlo más fácilmente mediante la combinación de teclas "a", "s","d" y "w". 

# Bitácora semanal 3 : Detección de patos 
El desafío de esta semana correspondió a la detección de patos dentro de un mapa haciendo uso de las funciones presentes en OpenCv identificándolos  por su color  y tamaño.Este desafío presentó una mayor dificultad respecto de los desafíos anteriores puesto que se requerió de una exhaustiva lectura del código  para entender lo que se requería y además de una grán cuota de investigación para entender cada una de las funciones necesarias para la implementación.

Lo que me representó mayor dificultad (y tomó más tiempo) fue encontrar los valores exactos en Hsv para  lograr filtrar el amarillo en los patos.
El programa, además de detectar patos  detecta las lineas del piso debido a que ambas son amarillas, para solucionar esto tendría que investigar si existe alguna función que  me permita distinguir las formas de los objetos detectados.Sin embargo estoy conforme con los resultados obtenidos. 

# Bitácora semanal 4 : Alarma de patos 
El desafío de esta semana consistió en construir una alarma que detenga el paso del duckiebot cuando este esté demasiado cerca de un pato.La realización de este desafío me pareció compleja ya que requería la unificación de código realizado en los desafíos anteriores y además era una tarea de múltiples pasos (medición, juntar desafíos, calcular constantes).Pero creo que con una buena lectura del código y entendiendo bien el tipo de datos que entregaba cada función el desafío era abordable. Se pudo lograr el objetivo de esta capacitación, el duckiebot activa una alarma roja cuando está cerca del pato y eventualmente se detiene cuando esta aún más cerca. A medida que se avanza en las capacitaciones se va incrementando la dificultad, sin embargo creo que el ritmo con el cual crece es el suficiente para  llegar a realizar cosas más complejas.

# Bitácora semanal 5 : Ubicación de Duckiebot 
El desafío de esta semana correspondía a lograr determinar la ubicación del Duckiebot dentro de un mapa mediante la detección de apriltags. Para realizar este desafío se necesitaba integrar lo aprendido en los desafíos anteriores, se  utilizó el valor encontrado para f (f=755.7431330677339),además de las fórmulas necesarias para la distancia y los comandos necesarios para dibujar la detección de la imagen. Este desafío no representó gran dificultad debido a que requería en gran parte de la aplicación de conceptos ya realizados por lo que correspondió más a una  composición de lo anterior más que empezar un desafío nuevo desde cero. Sin embargo me gustó el concepto de aplicar lo ya aprendido a diversas situaciones, mostrando las diferentes aplicaciones que se pueden lograr con las mismas herramientas. Lo que más me costó fue entender cómo funcionaba el detector de tags, una vez esto fue comprendido el trabajo me resulto bastante fluido.
