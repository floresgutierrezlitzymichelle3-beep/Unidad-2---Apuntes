# Unidad-2---Apuntes
TEMA
 Graficación2D

2.1 TRANSFORMACION BIDIMENSIONAL 

Se aplica una traslación en un objeto para cambiar su posición a lo largo de la trayectoria de una línea recta de
una dirección de coordenadas a otra. Convertimos un punto bidimensional al agregar las distancias de
traslación, tx y ty la posición de coordenadas original (x,y)
El par de distancia de traslación se llama vector de traslación o vector de cambio. Se pueden expresar las
ecuaciones anteriores en una sola ecuación matricial al utilizar vectores de columna para representar las
posiciones de coordenadas y el vector de traslación
Los polígonos se trasladan al sumar el vector de traslación a la posición decoordenadas de cada vértice y se
vuelve a generar el polígono utilizando un nuevo conjuntode coordenadas y vértices y las especificaciones
actuales de los atributos.

<img width="293" height="320" alt="image" src="https://github.com/user-attachments/assets/80e3226a-5005-4b54-9fd3-d59c70c05806" />

Se aplica una rotación bidimensional en un objeto al cambiar su posición a lo largo de la trayectoria de una
circunferencia en el plano de xy . Para generar una rotación, especificamos un ángulo de rotación θ y la
posición (x r , y r ) del punto de rotación (o punto pivote) en torno al cual se gira el objeto.

<img width="302" height="320" alt="image" src="https://github.com/user-attachments/assets/62c75552-9d4b-469b-9a54-124fcd6c57db" />

Una transformación de escalación altera el tamaño de un objeto. Se puede realizar esta operación para
polígonos al multiplicar los valores de coordenadas (x, y) de cada vértice por los factores de escalación s x y s y
para producir las coordenadas transformadas (x’, y’ )


2.1.1 TRASLACION 

Una traslación es el movimiento en línea recta de un objeto de una posición a otra. Movimiento de una figura, sin rotarla ni voltearla. "Deslizar".
La figura sigue viéndose exactamente igual, solo que en un lugar diferente. Se aplica una transformación en un objeto para cambiar su posición a lo largo de la trayectoria de una línea recta de una dirección de coordenadas a otra. 
Se aplica una traslación en un objeto para cambiar su posición a lo largo de la trayectoria de una línea recta de una dirección de coordenadas a otra. Convertimos un punto bidimensional al agregar las distancias de traslación, 
tx y ty la posición de coordenadas original (x,y)
El par de distancia de traslación se llama vector de traslación o vector de cambio. Se pueden expresar las ecuaciones anteriores en una sola ecuación matricial al utilizar vectores de columna para representar las posiciones de coordenadas 
y el vector de traslación
Los polígonos se trasladan al sumar el vector de traslación a la posición decoordenadas de cada vértice y se vuelve a generar el polígono utilizando un nuevo conjuntode coordenadas y vértices y las especificaciones actuales de los atributos.

<img width="337" height="272" alt="image" src="https://github.com/user-attachments/assets/61b24bd5-87ec-4dbf-9337-9e5de2561b8f" />

Una traslación es el movimiento en línea recta de un objeto de una posición a otra. Movimiento de una figura, sin rotarla ni voltearla. "Deslizar".
La figura sigue viéndose exactamente igual, solo que en un lugar diferente. Se aplica una transformación en un objeto para cambiar su posición a lo largo de la trayectoria de una línea recta de una dirección de coordenadas a otra. 
Se traslada un punto de la posición coordenada (X, Y) a una nueva posición (x’, y’) agregando distancias de traslación, Tx y Ty, a las coordenadas originales: x’ = x + Tx, y’ = y + Ty. 
El par de distancia de traslación (Tx, Ty) se denomina también vector de traslación o bien vector de cambio. 
Los polígonos se trasladan agregando las distancias de traslación especificadas a las coordenadas de cada punto extremo de la línea en el objeto. 
Los objetos trazados con curvas se trasladan cambiando las coordenadas definidoras del objeto. Para cambiar la posición de una circunferencia o elipse, se trasladan las coordenadas centrales y se vuelve a trazar la figura en la nueva localidad. 
Las distancias de traslación pueden especificarse como cualquier número real (positivo, negativo o cero). Si un objeto se traslada más allá de los límites del despliegue en coordenadas del dispositivo, el sistema podría retornar un mensaje de error, 
suprimir partes del objeto que sobrepasan los límites del despliegue o presentar una imagen distorsionada.

<img width="571" height="220" alt="image" src="https://github.com/user-attachments/assets/fa02d77c-d525-4235-bc05-fb65d860a4fc" />


<img width="270" height="186" alt="image" src="https://github.com/user-attachments/assets/9387b6c2-29a4-4173-8c8b-0d84a8aaf4d6" />

<img width="400" height="157" alt="image" src="https://github.com/user-attachments/assets/b2ed5420-0deb-4da3-a16d-0948b06b3fa3" />




2.1.2.ESCALAMIENTO 



Una transformación para alterar el tamaño de un objeto se denomina escalamiento. Dependiendo del factor de escalamiento el objeto sufrirá un cambio en su tamaño pasando
a ser mayor, o menor en su segmento de longitud. Esta es la transformación del objeto especialmente interesante, pues con ella se consigue el efecto Zoom.

<img width="320" height="262" alt="image" src="https://github.com/user-attachments/assets/45c441fc-2ecd-4178-ba0b-25841f74f3a4" />

La operación de escalado modifica la distancia de los puntos sobre los que se aplica, respecto a un punto de referencia. Para definir esta operación son necesarios dos factores de escala, Sx y Sy, según las direcciones x e y, y un punto o eje de referencia.
Cualquier valor numérico positivo puede asignarse a los factores de escalación Sx y Sy. 
Los valores menores que 1 reducen el tamaño de los objetos; 
Los valores mayores que 1 producen un agrandamiento. 
Si se especifica un valor de 1 para Sx y Sy se mantiene inalterado el tamaño de los objetos. 
Cuando a Sx y Sy se les asigna el mismo valor, se produce una escalación uniforme, la cual mantiene las propiedades relativas del objeto a escala. 
Escalado uniforme: El factor de escala es el mismo en las dos coordenadas, es decir Sx=Sy, y por lo tanto varía el tamaño pero no la forma del objeto.
Escalado diferencial: El factor de escala es distinto en cada dirección, es decir Sx es distinto de Sy, y se produce una distorsión en la forma del objeto.




2.1.3.ROTACION 


La transformación de puntos de un objeto situados en trayectorias circulares es llama rotación. Este tipo de transformación se especifica con un ángulo de rotación, el cual determina la cantidad de rotación de cada vértice de un polígono. 
Se pueden hacer que los objetos giren alrededor de un punto arbitrario o el punto pivote de la transformación de rotación puede colocarse en cualquier parte en el interior o fuera de la frontera exterior de un objeto, el efecto de la rotación consiste en oscilar el objeto con respecto a este punto interno. 
Para rotar un objeto (en este caso bidimensional), se ha de determinar la cantidad de grados en la que ha de rotarse la figura. Para ello, y sin ningún tipo de variación sobre la figura, la cantidad de ángulo ha de ser constante sobre todos los puntos. 

Los puntos también pueden ser rotados un ángulo θ con respecto al origen

<img width="320" height="82" alt="image" src="https://github.com/user-attachments/assets/8d8ca3b9-c792-48e9-9dbc-dda16a7c4e13" />

En forma matricial

<img width="320" height="112" alt="image" src="https://github.com/user-attachments/assets/778e2111-f909-467e-8423-43e1b712ae1c" />

En la figura se muestra la rotación de la casa 45º, con respecto al origen.

<img width="640" height="367" alt="image" src="https://github.com/user-attachments/assets/e7e05510-9a4e-4725-8b5b-4b59c96e02eb" />

Para generar una rotación, se especifica el ángulo de rotación 0, y el punto de rotación (pivote) sobre el cual el objeto será rotado. 
Los ángulos de rotación positivos definen una rotación en sentido contrario a las manecillas del reloj sobre el punto pivote (del eje X1 al eje X2), 
entonces los ángulos de rotación negativos producen una rotación en el sentido de las manecillas (del eje X2 al eje X1). 
Las Rotaciones son movimientos directos, es decir, mantienen la forma y el tamaño de las figuras. 
El sentido de rotación puede ser positivo (en contra del sentido horario) o negativo (a favor del sentido horario).       

<img width="862" height="346" alt="image" src="https://github.com/user-attachments/assets/7b7068e7-8e5a-44b9-ba7f-50425466e43b" />

Se aplica una rotación bidimensional en un objeto al cambiar su posición a lo largo de la trayectoria de una circunferencia en el plano de xy . 
Para generar una rotación, especificamos un ángulo de rotación θ y la posición (x r , y r ) del punto de rotación (o punto pivote) en torno al cual se gira el objeto.

<img width="565" height="373" alt="image" src="https://github.com/user-attachments/assets/708b8d76-de74-4fa5-a05a-6d36c0702233" />

Se aplica una rotación bidimensional en un objeto al cambiar su posición a lo largo de la trayectoria de una
circunferencia en el plano de xy . Para generar una rotación, especificamos un ángulo de rotación θ y la
posición (x r , y r ) del punto de rotación (o punto pivote) en torno al cual se gira el objeto.


2.1.4.SESGADO 

El sesgado es un tipo de transformación no rígida, pues existe una deformación del objeto original al aplicar dicha transformación. Existen dos tipos de sesgo: sesgo horizontal y sesgo vertical. 
Sesgo horizontal. Las coordenadas adyacentes al eje x permanecen fijas, los valores de y no cambian. 
Sesgo vertical. Las coordenadas adyacentes al eje y permanecen fijas, los valores de x no cambian. 

<img width="329" height="321" alt="image" src="https://github.com/user-attachments/assets/8714e8f5-0a6e-4fe0-ba40-e0c1582da3e7" />



2.2.REPRESENTACION MATERICIAL DE LAS TRANSFORMACIONES BIDIMENSIONALES


Coordenadas homogéneas y representación matricial
El uso de coordenadas homogéneas permite tratar todas las transformaciones geométricas como
una multiplicación de matrices.
Las coordenadas agregan un tercer componente a las coordenadas bidimensionales.
 De tal forma que, un punto (x,y) pasa a ser (x,y,W). El valor de W es generalmente 1.
Coordenadas homogéneas y representación matricial
El uso de coordenadas homogéneas permite tratar todas
las transformaciones geométricas como una multiplicación de matrices.
Las coordenadas agregan un tercer componente a las coordenadas bidimensionales. De tal forma
que, un
punto (x,y) pasa a ser (x,y,W). El valor de W es generalmente 1.
Representación matricial.
En el área de la graficación por computadora, es común encontrar la representación de las
ecuaciones de transformación por medio de matrices, y se pueden encontrar dos tipos de
notaciones para representarlas:
1.- Repesentando las coordenadas de un punto p como vectores renglón (en este caso una matriz
de transformación M en 2 dimensiones, multiplica al punto por la derecha para obtener el nuevo
punto p'.
p= [x1    x2],   p'=[x1    x2]= p*M
2.- Representando las coordenadas de un punto p como vectores columna, en este caso una
matriz de transformación M, multiplica al punto por la izquierda para obtener el nuevo punto p'.
       x1            x1'
 La matriz M1 contiene la información de ángulos y factores de escala
 La matriz M2 contiene los términos de traslación asociados al punto fijo y al centro de rotación
Para producir una secuencia de transformaciones hay que calcular las nuevas

<img width="1265" height="701" alt="image" src="https://github.com/user-attachments/assets/851bc3ea-5ddd-498f-91c7-e8eaf6a88e0d" />




2.3.TRAZO DE LÍNEAS CURVAS 



Bézier.Destacamos este elemento de dibujo de Inkscape ya que las herramientas de dibujo libre que incorporan la mayoría de programas vectoriales se basan en este concepto para el trazado de líneas curvas.
Este tipo de curvas fue desarrollado por Pierre Bézier por encargo de la empresa de automóviles Renault™ que buscaba una representación matemática para definir las 
transiciones suaves en la curvatura de las líneas de sus automóviles.

<img width="240" height="100" alt="image" src="https://github.com/user-attachments/assets/bc53089c-b7e5-490d-9d41-e8165fdd8473" />

<img width="226" height="88" alt="image" src="https://github.com/user-attachments/assets/b0c4b35f-ce0d-4ae4-a9ce-08de4be88265" />

B-spline.
es una función spline que tiene el mínimo soporte con respecto a un determinado grado, suavidad y partición del dominio. Un teorema fundamental establece que cada 
función spline de un determinado grado, suavidad y partición del dominio,
se puede representar como una combinación lineal de B-splines del mismo grado y suavidad, y sobre la misma partición. ​
El término B-spline fue acuñado por Isaac Jacob Schoenberg y es la abreviatura de spline básica.

<img width="250" height="202" alt="image" src="https://github.com/user-attachments/assets/6fb2945c-01cb-4fed-8139-ca55be16225b" />

<img width="259" height="194" alt="image" src="https://github.com/user-attachments/assets/4d85f946-8a4f-4c60-9b68-af7996b1721d" />



2.3.1.BÉZIER 



Curvas de Bézier:
Destacamos este elemento de dibujo de Inkscape ya que las herramientas de dibujo libre que incorporan la mayoría de programas vectoriales se basan en este concepto para el trazado de líneas curvas.
Este tipo de curvas fue desarrollado por Pierre Bézier por encargo de la empresa de automóviles Renault™ que buscaba una representación matemática para definir las transiciones suaves 
en la curvatura de las líneas de sus automóviles.

<img width="566" height="649" alt="image" src="https://github.com/user-attachments/assets/c6f3d549-b6b7-4ee4-8700-d1b15f9ac55a" />

Se generan a partir de funciones polinómicas de grado tres[1] que permiten la representación de cualquier forma curvada y evitan la complicación innecesaria de cálculos matemáticos que se produciría 
usando polinomios de mayor grado.
Cualquier trazado de estas características está definido por una serie de puntos por los que pasa la curva y otros exteriores a ella que definen sus puntos de inflexión, es decir, aquellos en
que cambia de curvatura, 
pasando de cóncava a convexa o viceversa.

<img width="532" height="354" alt="image" src="https://github.com/user-attachments/assets/a9e223f6-2490-47cb-8862-b5d3f72e07e9" />

En un trazado Bézier existen "manejadores" en cada uno de sus nodos de manera que se puede alterar la curvatura a voluntad para adaptar el trazo a cualquier forma imaginable, controlando la suavidad de las zonas de transición.Curvas de B-SPLINE:
Consideremos una parábola parametrizada en un intervalo [u1,u2] por c(u). Usando la multiafinidad de la polar, podemos expresar c(u) como un paso del algoritmo de de Casteljau,
 	
c(u) = c[u,u] =	u2-u
u2-u1	c[u1,u]+	u-u1
u2-u1	c[u,u2]  ,
 

y con otro paso del algoritmo de de Casteljau, pero esta vez usando nudos auxiliares u0,u3,
 	
c(u)
=
 	u2-u
u2-u1	(	u2-u
u2-u0	c[u0,u1]+	u-u0
u2-u0	c[u1,u2])
 
+
 	u-u1
u2-u1	(	u3-u
u3-u1	c[u1,u2]+	u-u1
u3-u1	c[u2,u3])  ,
(14)
 

con lo cual hemos expresado cualquier punto c(u) en función de tres vértices, c[u0,u1],c[u1,u2],c[u2,u 3], por ninguno de los cuales pasará en general la curva.  Ejemplo
Nótese que, en el caso particular en el que u0 = u1, u3 = u2, recuperamos precisamente el algoritmo de de Casteljau original para el polígono de control {c0 = c[u1,u1], c1 = c[u1,u2], c2 = c[u2,u2]}.
Por tanto, lo que hemos hecho ha sido generalizar el algoritmo de de Casteljau, mediante la introducción de dos nudos auxiliares. 
Para que todos los sumandos sean positivos en la parametrización, esta estará definida en el intervalo [u1,u2].
El efecto de esta generalización es acortar la curva de Bézier que correspondería al polígono, lo que nos servirá para unirla a otros tramos de curvas polinómicas.
Resumiendo, los pasos seguidos en el algoritmo han sido:

 	
 
r = 0)
    c[u0,u1], c[u1,u2], c[u2,u3]
 
r = 1)
    c[u1,u], c[u,u2]
 
r = 2)
    c[u,u]  .
 
(15)
 

El polígono B-spline para la parábola estará formado por los vértices {d0: = c[u0,u1],d1: = c[u1,u2],d2: = c[u2,u3]}.
Este es el algoritmo de de Boor para una curva parabólica de un único tramo. El algoritmo se generaliza sin dificultad a curvas de cualquier grado, n, y un solo tramo. 
El polígono estará formado por n+1 vértices, como corresponde a una curva polinómica de grado n, {d0,...,dn}, donde di = c[ui,...,ui+n-1]. 
La sucesión de nudos estará formada por 2n valores del parámetro, {u0,...,u2n-1}. 
Finalmente el algoritmo de de Boor consiste en la aplicación reiterada del algoritmo de de Casteljau,
 	

Por supuesto, c(u) = dn)0(u). La parametrización está definida en el intervalo final, [un-1,un]. 
<img width="420" height="156" alt="image" src="https://github.com/user-attachments/assets/1976d5e9-2a83-4f56-88d6-1a6bcda1e8ec" />
 
 


2.3.2.B-SPLINE 




En el subcampo matemático de análisis numérico, una B-spline o Basis spline (o traducido una línea polinómica suave básica), es una función spline que tiene el mínimo 
soporte con respecto a un determinado grado, suavidad y partición del dominio. Un teorema fundamental establece que cada función spline de un determinado grado, suavidad
y partición del dominio, se puede representar como una combinación lineal de B-splines del mismo grado y suavidad, y sobre la misma partición.​ El término B-spline fue acuñado 
por Isaac Jacob Schoenberg y es la abreviatura de spline básica. Las B-splines pueden ser evaluadas de una manera numéricamente estable por el algoritmo de Boor. De un modo simplificado,
se han creado variantes potencialmente más rápidas que el algoritmo de Boor, pero adolecen comparativamente de una menor estabilidad.
En el subcampo de la informática de diseño asistido por computadora y de gráficos por computadora, el término B-spline se refiere con frecuencia a una curva parametrizada 
por otras funciones spline, que se expresan como combinaciones lineales de B-splines (en el sentido matemático anterior). 
Una B-spline es simplemente una generalización de una curva de Bézier, que puede evitar el fenómeno Runge sin necesidad de aumentar el grado de la B-spline

<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/f44a724b-c4ae-40c6-8e5f-4741925d43f0" />

<img width="759" height="500" alt="image" src="https://github.com/user-attachments/assets/d779527e-f974-4c80-9ea4-644e9eb383cc" />

Creación de una curva B-Spline
1.  	Active la herramienta B-Spline de una de las siguientes maneras:
• En lasubpestaña Básico de la caja de herramientas de modelado, haga clic con el botón derecho en la herramienta Pluma para ver opciones de herramientas adicionales y seleccione B-Spline .

<img width="242" height="84" alt="image" src="https://github.com/user-attachments/assets/385fc53d-921e-482b-af9a-00fd98cb9511" />

• En lasubpestaña Curva de la caja de herramientas de modelado, haga clic en B-Spline .

• En la barra de menú, en Geometría > Paleta de curvas , haga clic en B-Spline .
<img width="979" height="548" alt="image" src="https://github.com/user-attachments/assets/5496e549-dd58-4faf-a54b-8bbd88f7ae5a" />



2.4.FRACTALES 



Un fractal es un objeto geométrico cuya estructura básica, fragmentada o irregular, se repite
a diferentes escalas.[1] El término fue propuesto por el matemático Benoît Mandelbrot en
1975 y deriva del Latín fractus, que significa quebrado o fracturado. Muchas estructuras
naturales son de tipo fractal. La propiedad matemática clave de un objeto genuinamente
fractal es que su dimensión métrica fractal es un número no entero.
Si bien el término "fractal" es reciente, los objetos hoy denominados fractales eran bien
conocidos en matemáticas desde principios del siglo XX. Las maneras más comunes de
determinar lo que hoy denominamos dimensión fractal fueron establecidas a principios del
siglo XX en el seno de la teoría de la medida.

<img width="259" height="194" alt="image" src="https://github.com/user-attachments/assets/9d070dd8-b54d-415f-8089-60e5dd28b7c5" />
Geometría Fractal

<img width="306" height="165" alt="image" src="https://github.com/user-attachments/assets/ef790fce-c578-4b35-b54e-61e54cebe8fe" />

Es geometría que no distingue entre conjunto matemático y objeto natural. Este nuevo paradigma engulle paradigmas anteriores
proyectando un modelo que inagura una nueva zona o región de lo real.
Tómese un número complejo, multiplíquese por sí mismo y súmese el número inical; tómese el resultado, multiplíquese por sí mismo,
súmese el inicial... y así sucesivamente. A esta iteración en principio errática se le asignan puntos sobre un plano. Disponga papel, lápiz y
moneda con cara y cruz, fijemos ciertas reglas para cada lanzamieno; por ejemplo desplazar el punto X centímetros al noreste si sale cara y
acercarse un 50% al centro inicial si sale cruz. Se perfila, progresiva y sorprendentemente el dibujo de la hoja de helecho (véase fig. 1)
mientras el ordenador hace esta tarea menos ardua en pantalla y en décimas de segundo.
Conjunto de julia
Los conjuntos de Julia, así llamados por el matemático Gaston Julia, son una familia de conjuntos
fractales que se obtienen al estudiar el comportamiento de los números complejos al ser iterados por una
función holomorfa.
El conjunto de Mandelbrot es el más conocido de los conjuntos fractales y el más
estudiado. Se conoce así en honor al matemático Benoît Mandelbrot, que investigó
sobre él en la década de los setenta del siglo XX.
Este conjunto se define así, en el plano complejo:
Sea c un número complejo cualquiera. A partir de c, se construye una sucesión por
inducción:

<img width="176" height="176" alt="image" src="https://github.com/user-attachments/assets/001e015f-1663-4c38-bd13-e6000f320440" />
<img width="211" height="239" alt="image" src="https://github.com/user-attachments/assets/ac0d7049-0769-400e-9d60-d4202386b1bb" />



2.5.USO Y CREACION DE FUENTES DE TEXTO 


Como ya sabéis, en Silo somos unos enamorados de las tipografías. Hace pocos días estuvimos viendo algunas de las mejores con estilo outline, pero antes ya repasamos las handwritten,
o las creadas para mostrar números. Pero hoy nos queremos en otra situación, y es cuando nos llega un proyecto en el que, entre otras tareas (o quizás sea la principal), 
está la de que tenga una tipografía propia. Es decir, nuestro cliente quiere que diseñemos una fuente tipográfica personal y única para, por ejemplo, usarla en sus web, su cartelería, 
o que forme parte de la imagen de su empresa. ¿Cómo podemos conseguirlo?.

Lo primero es pensar que solo tendremos que con crear todas las letras del abecedario en nuestro software de diseño favorito, como Illustrator, tendremos ya todo el trabajo hecho. 
Pero aunque este punto casi siempre vamos a tener que hacerlo, necesitaremos otras herramientas, ya que normalmente nuestro cliente va a querer poder instalar la tipografía en su ordenador 
para utilizarla a su antojo

Es decir, es necesario que una vez hayamos diseñados los diferentes glifos de nuestra tipografía, los empaquetemos en un archivo que se pueda instalar y usar en cualquier sitio. 
Y sobre este tipo de programas son de los que os queremos hablar hoy. Aquellos que nos van a permitir crear, gestionar y empaquetar una tipografía, para que posteriormente pueda ser exportada en un archivo. Sobre los tipos de archivos de una tipografía, es muy recomendable este artículo de Javier Balvín sobre formatos, licencias, etc de tipografías, que seguro que os resolverán muchas dudas en este aspecto.

El proceso para crear una tipografía lo podemos dividir, a muy grandes rasgos, en tres pasos:

Creación y diseño de cada glifo de la tipografía
Asignación de cada glifo a su letra/número/símbolo correspondiente, y aplicarle su correspondiente espaciado, kerning, etc
Exportación de la tipografía
En la lista de herramientas que os queremos mostrar hoy, veremos algunas en las que podemos realizar los tres pasos dentro de ellas, mientras que otras solo se podrán hacer los dos últimos, o que funcionan como un plugin dentro de otro programa. La elección que debéis hacer entre uno u otro es muy personal. Si estáis muy acostumbrados a trabajar con Illustrator, quizás queráis mejor una herramienta que os permita trabajar ahí. O si os gusta más tener todo centralizado en un solo lugar, mejor la que os permita realizar todo el proceso en un solo sitio.

Pero antes de poder decidirnos entre ellos, tenemos que ver las opciones disponibles. Así que vamos con ellas.

<img width="799" height="449" alt="image" src="https://github.com/user-attachments/assets/531c4859-8e26-45e1-b51a-11ad6cdd0b05" />

FontLab posiblemente sea la más conocida en la lista para los que alguna vez habéis trabajado con tipografías. 
Es una herramienta integral, que nos va a permitir hacer todo el proceso de creación de una tipografía dentro del propio programa, con múltiples opciones. 
A tener en cuenta un punto muy importante, y es que podemos decir que FontLab tiene una versión profesional por unos 500€, y otra básica llamada TypeTool por 54€, ambas disponibles para Windows y Mac. TypeTool no es más que una versión de FontLab con algunas características recortadas, pero que seguro que son suficientes para los que estéis empezando.

Disponible para Windows y Mac
Puedes crear la tipografía dentro del propio programa, o importarla desde un programa externo
Versión de prueba de 30 días, y versiones de pago por 504€ (FontLab) o 54€ (TypeTool)
Soporta la mayoría de los formatos de fuentes
Ir a FontLab

FontForge, herramienta para crear tipografías personalizadas

<img width="799" height="451" alt="image" src="https://github.com/user-attachments/assets/67860e46-8b24-4525-a858-7f612ad62381" />

<img width="799" height="551" alt="image" src="https://github.com/user-attachments/assets/7c1a972b-9f84-40d4-8ebb-2af7c91d0cf3" />

conjuntos de caracteres (letras, números, símbolos) con un diseño específico que definen la apariencia visual de un documento. Su uso implica seleccionar tipografías que mejoren la legibilidad y transmitan emociones, mientras que su creación es el diseño de nuevas familias tipográficas. 
Uso de Fuentes de Texto (Tipografía):
Clasificación: Se dividen principalmente en con serifa (tradicionales), sin serifa (modernas), manuscritas y decorativas.
Legibilidad: Se recomienda el uso de fuentes claras y legibles (ej. sans-serif) para el cuerpo del texto y limitar el uso a 1 o 2 familias para mantener la coherencia visual.
Aplicación: El diseño tipográfico incluye el manejo de peso, tamaño, interlineado y alineación, elementos ajustables en herramientas como Figma. 
Creación de Fuentes de Texto:
Diseño: Implica el arte de organizar las letras y definir su estructura, a menudo comenzando por el diseño de glifos en programas vectoriales.
Tipos de Archivos: Las fuentes se crean como archivos independientes de las aplicaciones (ej. .ttf, .otf), lo que garantiza su portabilidad. 

 Bibliográficas
 

 (2012, 21 septiembre). https://fernandez-torres-jose.blogspot.com/2012/09/21-transformaciones-bidimensionales.html

 B-Spline. (s. f.). https://learn.foundry.com/modo/content/help/pages/modeling/create_geometry/b_spline.html

 Liz. (2019, 14 octubre). Curvas. https://lizethazucenavazquezvazquez.blogspot.com/2019/10/curvas.html

 Serrano, A. (2022, 17 enero). 5 Herramientas para crear nuestra propia tipografía. Silo Creativo. https://www.silocreativo.com/5-herramientas-para-crear-nuestra-propia-tipografia/

 Unknown. (s. f.). Curvas de Bézier. https://oscarhumbertoramirezcruzgraficacion.blogspot.com/2017/11/curvas-de-bezier.html

 Martin, J. A. C. (s. f.). Trazo de líneas curvas. https://graficacion-jakiealexander-chanmartin.blogspot.com/2019/10/trazo-de-lineas-curvas.html

 Valdes, A. S. (2013, 24 septiembre). 2.4 Representación matricial. https://graficacionito.blogspot.com/2013/09/24-representacion-matricial.html

 Unidad 2. (s. f.). https://jesusyliz18.blogspot.com/p/unidad-2_13.html

 Fractales. (s. f.). https://fernandez-torres-jose.blogspot.com/2012/08/fractales.html
 
