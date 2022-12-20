### Indicadores del proyecto


Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Cano Gómez, Carlos](https://github.com/carloscg00) | 68 | 14 | 413 | 8 | 3 | Implementación de la funcionalidad recuento Borda, así como sus pruebas correspondientes. 
[Martín Núñez, Ángel](https://github.com/angmarnun1) | 65 | 7 | 266 | 6 | 4 | Implentación de la funcionalidad de votaciones con varias preguntas y sus respectivos tests.
[Mendoza Matos, Sergio Eduardo](https://github.com/sergiomdza) | 63 | 7 | 251 | 6 | 4 | Implementación de la funcionalidad Hare y Droop y sus test correspondientes
[Pastor Fernández, Ginés](https://github.com/Ginpasfer) | 71 | 42 | 388 | 8 | 4 | Implementación de la funcionalidad Ley Dhont y método Imperiali, así como sus pruebas correspondientes.
**TOTAL** | 267  | 70 | 1318 | 28 | 15 | -

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [decide-part-utrera-1](https://github.com/Decide-Part-Utrera/decide-part-utrera-1): Este subgrupo es el encargado de añadir funcionalidades nuevas al modulo de Visualización. 
* [decide-part-utrera-2](https://github.com/Decide-Part-Utrera/decide-part-utrera-2): Este subgrupo es el encargado de añadir funcionalidades nuevas al modulo de Censo. 
* [decide-part-utrera-3](https://github.com/Decide-Part-Utrera/decide-part-utrera-3): Este subgrupo es el encargado de añadir funcionalidades nuevas al modulo de Post-procesado. 

## Resumen ejecutivo 
La labor de nuestro equipo consiste en ofrecer funcionalidades relacionadas al postprocesado de una votación. Mediante el postprocesado se busca evaluar los resultados de una votación y asignarle una puntuación al resultado final, según el tipo de postprocesado que se haya escogido. El trabajo se ha dividido en 3 partes, en las que cada miembro implementa un tipo de postprocesado, de orma que habrá varias maneras de tratar las puntuaciones asociadas a las votaciones, pudiendo dar lugar a diferentes puntuaciones dependiendo del método que se escoja. Las funcionalidades implementadas son las siguientes:

* **Ley d'Hont**: este método consiste en dividir los resultados obtenidos en cada una de las opciones y el número de escaños asignados a esa opción más uno. Reparte los escaños dentro de una circunscripción de manera proporcional. Para cada escaño a asignar, se calcula el cociente de cada opción, y a los cocientes más altos serán aquellos a los que se le asigne un escaño. Este sistema es el utilizado en las elecciones políticas en España para contar los escaños de cada partido.

* **Múltiples preguntas**: Se decidió ofrecer una propuesta que permitiese realizar votaciones con más de una pregunta. En un principio, el trabajo solo soportaba una votación para una pregunta de la que se realizaba el postprocesado tras el recuento. Gracias al nuevo método implementado, será posible realizar votaciones con más de una pregunta y posteriormente postprocesar los resultados y ordenarlos de mayor a menor.

* **Método Imperiali**: Método de postprocesado de una votación que se utilizó en Italia, entre los años 1956 y 1991. Este método consiste en aplicar una fórmula que se utiliza en los sistemas de representación proporcional con el fin de representar el número de votos requeridos para obtener un escaño. Si se elige un número “n” de escaños y se recogen “m” votos válidos, se establece un cociente ‘q’ que servirá para repartir los votos. Este cociente se calcula de la siguiente manera: “q = m / (n+2)”, aproximando el resultado al entero más próximo. Por lo que de esta manera se hará un reparto de escaños en cuanto a la cantidad de votos recibidos por cada candidato, siendo el número de escaños el cociente de dividir el número de votos entre ‘q’. Además, si al hacer el reparto de escaños todavía queda alguno que no se le haya asignado a ningún partido, este se asignará por el método del resto mayor; en este método se le asigna el escaño al partido que más votos residuo tenga, siendo votos residuo el resto de dividir el número de votos entre ‘q’.

* **Recuento Borda**: En el recuento de Borda, cada papeleta asigna una puntuación a cada candidato, dependiendo de la posición que tengan en el orden de preferencias de esa papeleta, por lo que, mientras más preferente, más puntos. Por ejemplo, si hay un número m de candidatos, el primer candidato en el orden recibe m-1 puntos, el segundo m-2 puntos, así sucesivamente hasta que el último candidato en el orden recibe cero puntos. Cada papeleta genera una puntuación, y luego todas esas puntuaciones son sumadas para obtener la puntuación final de cada candidato.

* **Cociente Hare**: La cuota Hare o cociente Hare es una fórmula utilizada en algunas formas del sistema de Voto Único Transferible (STV) y el método de mayor resto de representación proporcional de listas de partidos. En estos sistemas de votación, la cuota es el número mínimo de votos necesarios para que un partido o candidato obtenga un escaño, y la cuota Hare es el número total de votos dividido por el número de escaños.

* **Cociente Droop**: El cociente o cuota Droop es la cuota más utilizada en las elecciones celebradas bajo el sistema de voto único transferible (STV). También se usa a veces en elecciones celebradas bajo el método de mayor resto de representación proporcional de lista de partidos (RP de lista). En una elección de STV, la cuota es el número mínimo de votos que debe recibir un candidato para ser elegido. Todos los votos que recibe un candidato por encima de la cuota se transfieren a otro candidato.

### Descripción del sistema 
El subsitema realizado por los componentes de nuestro equipo de trabajo se enfoca en el módulo de postprocesado, encargado de recibir la información obtenida del módulo voting, postprocesarla (como su nombre indica) y pasarla al módulo de visualización.
Nuestro incremento ha consistido en crear 5 funciones relacionadas al postprocesado.

Nuestro desarrollo se ha concentrado en la edición de dos archivos incluidos en la carpeta decide del proyecto, views.py y tests.py. En el archivo views.py se han implementado las funciones realizadas, y en el archivo test.py se ha comprobado con varios test para cada método, que estos funcionan tal y como era previsto.

Los métodos realizados por nuestro equipo se resumen en el siguiente listado:
-	Implementación de la aplicación de paridad a los resultados (issue #1)
-	Implementación del algoritmo de la ley d'Hont (issue #2)
-	Implementación del algoritmo de recuento Borda (issue #3)
-	Implementación del soporte de diferentes tipos de votación (issue #4)
-	Implementación del algoritmo de Imperiali (issue #7)
-       Implementación del algoritmo de Hare (issue #33)
-       Implementación del algoritmo de Droop (issue #34)

Para que estas mejoras se reflejaran visualmente en la aplicación desplegada, tuvimos que realizar los siguientes cambios en el subsistema Voting:
-	Implementación de la introducción del número de escaños deseado para la votación
-	Implementación de la selección de tipo de votación deseada

Para ello, se ha modificado el modelo Voting dentro del archivo models.py para que se pueda introducir el número de escaños que queremos incluir a la votación, además de un campo para la selección del tipo deseado.

**Ley d’Hont**

Este método implementa la funcionalidad de la ley d’Hont para el módulo de postprocesado. Le pasamos como parámetros las opciones, con el número de votos obtenidos para cada una, y el número de escaños a asignar entre todas las opciones.

En esta función, primero recorremos cada una de las opciones pasadas como parámetro, para asignarle el valor 0 a su atributo ‘postproc’.
Luego, creamos una variable ‘escano’, que irá cogiendo valores desde el 0 hasta el valor ‘numEscanos’ pasado como parámetro.
Dentro de este bucle, creamos una lista vacía ‘recuento’. Luego, volvemos a recorrer las opciones pasadas.
Para cada opción, creamos una variable r, cuyo valor será el resultado de la división entre el valor de ‘votes’ de dicha opción, y el valor de ‘postproc’ (+1) también de dicha opción. Este valor será añadido al final de la lista creada.
Luego de este bucle de opciones, pero aún dentro del bucle de rango; crearemos una variable ‘ganador’ cuyo valor será la posición del valor más alto de la lista ‘recuento’. Después, incrementaremos en 1 el valor ‘postproc’ de la opción ganadora.
Finalmente, devolveremos como respuesta la variable options.

A este método le llamamos cuando elegimos el valor ‘DHONT’ como tipo de la votación.

Hemos realizado 5 test relacionados a este algoritmo, para comprobar diferentes situaciones de votos:
-	Con resultados fácilmente calculables a mano
-	Con opciones muy repartidas
-	Con opciones poco repartidas
-	Sin escaños
-	Con mismo número de votos para todas las opciones

Para todos estos test, primero definimos el tipo de la votación, que en este caso será ‘DHONT’. Luego definimos las opciones existentes, con los diferentes valores de ‘votes’ escogidos, y definimos el número de escaños a repartir.
Después, se especificarán los resultados esperados, y por último se comprobará que la respuesta sea 200 OK y que el resultado sea el esperado.

**Algoritmo de recuento Borda**

Este método implementa la funcionalidad del algoritmo de recuento Borda para el módulo de postprocesado. Le pasamos como parámetros las opciones, con el número de votos obtenidos para cada una. Dicho algoritmo no se usa para el reparto de escaños, sino para un procesado de los votos recogidos. Este recuento puede ser compatible a los diferentes algoritmos de repartos de escaños.

En esta función, primero hacemos una copia de las opciones introducidas, en una variable de nombre ‘res’.
Recorreremos las opciones existentes en la variable ‘res’. Crearemos una variable ‘votosTotal’ de valor 0, crearemos una variable ‘opciones’ que contiene el número de opciones existentes.
Luego, inicializaremos un bucle con una variable ‘i’, que tomará valores desde 0 hasta el valor ‘opciones’.
Crearemos una variable ‘votosOpcion’, cuyo valor es la posición ‘i’ en el atributo ‘votes’ de dicha opción.
Crearemos una variable ‘votosBorda’, cuyo valor será el resultado de la multiplicación entre el valor de la variable ‘votosOpcion’ y el valor de la variable ‘opciones’ menos la variable ‘i’.
Luego, a la variable ‘valorTotal’ le sumaremos el valor calculado en ‘votosBorda’.
Fuera del bucle rango, pero aún dentro del bucle de opciones, asignaremos el valor de la variable ‘votosTotal’ al atributo ‘votes’ de la opción recorrida.
Fuera del bucle de opciones, ordenaremos la variable ‘res’ en sentido decreciente según los valores de los atributos ‘votes’.
Finalmente, devolveremos la variable ‘res’.

Como se ha mencionado anteriormente, esta función no está orientada al reparto de escaños, sino a un recuento de tipo Borda de los votos recogidos. A la hora de usar este algoritmo, deberemos hacer una llamada al método desde el parámetro options que le pasamos a los métodos de Imperiali o D’Hont.

Este algoritmo lo hemos realizado como complemento a los algoritmos D’Hont e Imperiali, y se han realizado 6 test correspondientes a dichas opciones:
-	Uno con recuento de votos aleatorios, y algoritmo D’Hont
-	Uno con recuento de votos iguales, y algoritmo D’Hont
-	Uno con recuento de votos iguales, y algoritmo D’Hont sin número de escaños
-	Uno con recuento de votos aleatorios, y algoritmo Imperiali
-	Uno con recuento de votos iguales, y algoritmo Imperiali
-	Uno con recuento de votos iguales, y algoritmo Imperiali sin número de escaños

Para todos estos test, primero definimos el tipo de la votación, que en este caso será ‘DHONTBORDA’ o ‘IMPERIALIBORDA’. Luego definimos las opciones existentes, con los diferentes valores de ‘votes’ escogidos (que serán listas), y definimos el número de escaños a repartir.
Después, se especificarán los resultados esperados, y por último se comprobará que la respuesta sea 200 OK y que el resultado sea el esperado.

**Imperiali**

Couta Imperiali: El primer paso en este algoritmo es definir las variables iniciales, que nos ayudarán a resolver el algoritmo, entre ellos las siguientes variables: ‘res’ para ir construtendo la respuesta final, ‘escanos_cociente’ para ir calculando los cocientes de los escaños, un arreglo vació ‘residuos’ donde guardaremos los escaños residuos para la segunda vulelta y algunos contadores.

Lo primero que hace el algoritmo es verificar que el numero de escaños y que el número de votos sea mayor a cero. Si esta condición se cumple entonces podemos empezar con el algoritmo. Si no, el algoritmo les asigna a todos cero escaños y regresa el resultado.

El primer paso después es ir por cada opción y calcular su cociente ‘q’ con la siguiente fórmula: q = m/n+2 donde ‘m’ es el número de votos válidos y n el número de escaños a repartir.

Una vez calculada la lista de cocientes, comienza un proceso iterativo donde empieza a recorrer de nuevo todas las opciones votadas y les asigna un número de escaños en función a su cantidad de votaciones y el cociente previamente definido.

Una vez que este proceso termina, el algoritmo recalcula los escaños sobrantes, los ordena y vuelve a repartir los escaños. Y finalmente se encarga de preparar todos estos datos para retornar la información ya con los escaños seleccionadas.

**Cociente Hare**
Para este algoritmo se creó una nueva función que recibe como parametros que recibe como parametros el número de todos votos optenidos en cada una de las opciones y el número de escaños a repetir.

Esta fórmula es muy utilizada en sistemas de representación proprocional, para calcular el número de voto requeridos para obtener un escaño. Para lograrlo, lo primero que hace es obtener el total de votos válidos y lo guarda en una variable 'm'. Después, le toca calcular el cociente 'q', que resulta de dividir el número de votos válido entre el numero de escaños a repatir.

Una vez calculados los valores iniciales, se empieza un proceso iterativo de dos partes donde se asignan los escaños votantes a las opciones con más votos obtenidos en función de la cantidad total de votos y el cociente previamente calculado. Una vez terminado ete proceso, comienza otro proceso para asignar los escaños restantes, para ello, calcula la diferencia entre los votos totales menos el equivalente de votos que fue utilizado para asignar los escaños anteriores entre el cosciente 'q'.

**Cociente Droop**
Este cociente es una fórmula utilizada en sistemas de representación proporcional que representa el número de votos necesarios para obtener un escaño. Para ello se generó un algoritmo que ejecute los cálculos y asigne a cada opción, un número de escaños.

Este algoritmo primero se encarga de calcular los valores iniciales que son: 'n' - número de escaños, 'm' - número de votos válidos y q - cociente de votos requeridos que se calcula de la siguiente manera q = 1 + (m/n+1) con q aproximado al entero más próximo.

Una vez calculados los valores iniciales, se empieza un proceso iterativo de dos partes donde se asignan los escaños votantes a las opciones con más votos obtenidos en función de la cantidad total de votos y el cociente previamente calculado. Una vez terminado ete proceso, comienza otro proceso para asignar los escaños restantes, para ello, calcula la diferencia entre los votos totales menos el equivalente de votos que fue utilizado para asignar los escaños anteriores entre el cosciente 'q'.

### Visión global del proceso de desarrollo  
Para la realización del proyecto, de decidió realizar una integración junto a otros dos grupos. De esta forma, se opta por un proyecto part.  

Para dicha integración se creó una organización dentro de GitHub, desde la cual partirían los tres repositorios de los grupos y el repositorio final donde se integraría todo.  

La estructura tomada para el desarrollo consiste en un fork desde el repositorio proporcionado de decide y, desde este, otros tres forks correspondientes a cada uno de los distintos grupos.  

Para comunicarnos, tanto dentro de un mismo grupo, como entre los diferentes grupos, se han utilizado las herramientas WhatsApp y Discord, dos aplicaciones que todos los integrantes del proyecto conocían a la perfección y que, por tanto, han agilizado los procesos de comunicación.  

Por otro lado, para gestionar las ramas, hemos seguido un modelo en el que hemos tenido en cuenta el nombre de la issue. Este ha sido el siguiente: task-0XX-nombre-de-la-tarea. En un principio solo se estaba utilizando el nombre de la tarea, pero posteriormente se editó de esta forma para agilizar la comunicación entre los miembros. 

En cuanto la estructura de commits, los grupos se pusieron de acuerdo entre ellos para mantener una línea similar. En nuestro caso, al principio se utilizó un titulo con el nombre de la tarea para que el resto de miembros del grupo conocieran fácilmente que encontrarían en dicho commit. Sin embargo, se sustituyó por un título que describiera el cambio, siendo este escrito en imperativo para seguir con las buenas prácticas. No obstante, cuando un cambio es muy pequeño y es totalmente controlado (cambiar una versión en el requirements.txt o incluir un archivo yml que sabemos que esta libre de fallos) hemos permitido que se pueda realizar un commit directamente a master como un pequeño hot-fix para no crear demasiadas ramas innecesarias. Sabemos que no es para nada una buena práctica y, por tanto, hemos evitado realizar este tipo de actos.

Así mismo, los grupos han contado con la Wiki de GitHub para realizar la documentación. Para ello, todos han seguido unas plantillas proporcionadas en la que se debía incluir una portada que agilizara el reconocimiento del equipo, el documento del proyecto que debía explicar, entre otras cosas, las funcionalidades al detalle, el proceso de desarrollo y el entorno preparado, y un diario de equipo donde se iban detallando las actas realizadas. Además, a este último se le ha añadido un registro de incidencias.  

Además de las herramientas ya mencionadas, se han utilizado otras que facilitaran el seguimiento y desarrollo del proyecto, quedando la mayoría de estas en común con el resto de grupos:  

* **Codacy/SonarCloud**: es una plataforma que se utiliza para qrealizar análisis automáticos del código de nuestros programas. Su uso ha ayudado al cumplimiento de buenas prácticas y a no aumentar la deuda técnica del proyecto.
* **LiveShare**: es una extensión de Visual Studio Code que permite trabajar varias personas al mismo tiempo sobre la misma rama y compartiendo una única consola. Aunque mayoritariamente se ha trabajado individualmente, su uso ha evitado la aparición de incompatibilidades varias veces.
* **GitFame**: es una herramienta utilizada para llevar un recuento de las contribuciones de cada uno de los colaboradores en Git. Gracias a su comando, desde la propia consola del IDE se puede comprobar cuantas líneas de código y cuantos commits (entre otras cosas) ha realizado cada participante. Su uso, por tanto, ha ayudado a conocer cual iba siendo el progreso de cada uno de los miembros del grupo.
* **Clockify**: es una herramienta que permite medir el tiempo dedicado a cada tarea. Su uso ha permitido llevar un control de las horas invertidas en el proyecto de cada uno de los miembros y, por tanto, un seguimiento de que todos los participantes trabajaran por igual.  

Para la implementación de las funcionalidades añadidas, hemos seguido los siguientes pasos:  
1. Se crea la issue en GitHub. Se añade la label, el proyecto y la milestone correspondiente y se le añade a la persona encargada.
2. Cuando la persona asignada se disponga a trabajar en la tarea, debe crear la rama tal y como se ha descrito anteriormente y mover en el tablero kanban la tarea a In Progress. 
3. Una vez finalizada la tarea o si el desarrollador ve conveniente subir cualquier cambio, el integrante debe hacer un push de los commits a su rama y realizar una pull request a la rama develop.
4. Dos integrantes diferentes al autor deben revisar la pull request y este, o el propio autor con el visto bueno del revisor, hacer el merge hacia la rama develop.
5. Tras esto, el desarrollador debe mover su tarea a Done y cerrar la issue.


### Entorno de desarrollo 
Durante el desarrollo del proyecto, los integrantes del grupo han usado el mismo entorno de desarrollo. Como IDE se ha usado Visual Studio Code,ya que todos los miembros del equipo estaban acostumbrados a esta herramienta.Como sistema operativo se ha usado Ubuntu 24.04.1 LTS tal y como se pedía en la asignatura, y para la ejecución del sistema se ha usado un entorno virtual de python en el que se instalan todas las dependencias necesarias para la correcta ejecución de la aplicación.

Para la instalación del sistema operativo, todos los integrantes de nuestro grupo han utilizado un USB booteable el cual instala la versión de Ubuntu 24.04.1 LTS. Todos los integrantes del grupo al completo han instalado Ubuntu en una partición de sus discos duros (Carlos Cano Gómez, Ángel Martín Núñez y Ginés Pastor Fernández), ya que era lo más cómodo para trabajar con la asignatura.

Para desplegar el proyecto correctamente es necesario utilizar un sistema operativo Linux, y seguir los pasos que se enumeran ahora:

1. Descargar o clonar el repositorio del proyecto que se encuentra en: [https://github.com/Decide-Part-Utrera/decide-part-utrera-3](https://github.com/Decide-Part-Utrera/decide-part-utrera-3).

2. Crear un entorno virtual en su propia maquina y activarlo:
* **Comando para crear el entorno virtual**: `python3 -m venv [nombre del entorno, p.e. "egc"]`
* **Comando para activar el entorno virtual**: `source [nombre del entorno, p.e. “egc”]/bin/activate virtual`

3. Accedemos ahora al archivo requirement.txt y comprobamos que lo que contiene este archivo es lo siguiente:
*   <code>Django==2.0</code>
*   <code>pycryptodome==3.6.6</code>
*   <code>djangorestframework==3.7.7</code>
*   <code>django-cors-headers==2.1.0</code>
*   <code>requests==2.18.4</code>
*   <code>django-filter==1.1.0</code>
*   <code>psycopg2==2.8.4</code>
*   <code>django-rest-swagger==2.2.0</code>
*   <code>coverage==4.5.2</code>
*   <code>django-nose==1.4.6</code>
*   <code>jsonnet==0.12.1</code>


4. Instalamos los requisitos para el funcionamiento del proyecto:   
<code>pip install -r requirements.txt</code>

5. Creamos nuestra base de datos con PostgreSQL:  
`sudo su - postgres`  
`psql -c "create user decide with password 'decide'"`  
`psql -c "create database decide owner decide"`  

6. Tras esto entramos en la carpeta del proyecto y preparamos la base de datos con las primeras migraciones:  
`./manage.py makemigrations`  
`./manage.py migrate`  

7. Creamos un super usuario para permitir el incio de sesión en el apartado de administrador:  
`./manage.py createsuperuser`  

8. Editamos local_settings.py con los datos utilizados para la creacion de postgres. Por ejemplo:  
![Imagen archivo local_settings.py de ejemplo](https://ibb.co/BGkvK7g)

9. Corremos el proyecto para comprobar que todo ha funcionado:  
`./manage.py runserver`

### Ejercicio de propuesta de cambio
En primer lugar se realiza una reunión para proponer el cambio (también podría darse el visto bueno de forma más ágil por mensajería instantánea). Una vez se tenga el visto bueno, se empieza el proceso de cambio:
1. En primer lugar se crea una Issue, se pone un título que describa la propuesta y se marca con la etiqueta y milestone correspondiente.   
![Imagen issue](https://ibb.co/qs3BLgg)  

2. Una vez hecho esto, se añade al tablero Kanban, donde se hará un seguimiento de ella. En principio se pone en To do. Una vez la tarea pase a ser realizada se traslada a In progress y se crea la rama correspondiente de la siguiente forma: task-0XX-nombre-de-la-tarea.   
![Imagen tablero kanban](https://ibb.co/C9gWR3P)

3. Teniendo lista la rama, clonamos el repositorio con git clone y con git branch y el nombre de la rama cambiamos a ella.   
![Imagen cambio de rama](https://ibb.co/WP7tTWw)  

4. Se realiza el cambio correspondiente en la rama y se realiza git commit -a  se le añade un mensaje que describa el cambio. Este debe ser en imperativo.  

5. Realizamos git push para subir los cambios al remoto y abrimos una pull request que se le debe asignar a dos personas para que la revisen. Se pasa la issue en el tablero Kanban a In review.  
![Imagen pull request aceptada](https://ibb.co/hyBnCgy)  

6. Una vez aceptada se moverá esta a Done y se cerrará la issue.  
![Imagen tarea cerrada](https://ibb.co/4s48yfw)


### Conclusiones y trabajo futuro
Tras la finalización del proyecto hemos generado una serie de conclusiones sobre el proceso y los resultados finales que nos gustaría resumir en los siguientes puntos:

En un principio, no se generó un plan de incidencias tan sólido cómo para poder manejar los problemas que eventualmente enfrentamos con el desistimiento de una tercera parte del equipo. Esta fue una incidencia que desestabilizó bastante al equipo y que no fue manejado de la manera más óptima posible. Pues las tareas se desorganizaron y el equipo se desmotivó, lo que ocasionó un efecto dominó que acbó con toda la estrategia planteada en un principio. Y tuvo consecuencias fuertes para el equipo cómo que no pudieramos entregar algo sólido y presentable en el M2, cómo que el resto de equipos no quisieran integrar con nosotros por la falta de tiempo.

Es cierto que uno de los aspectos más importantes a mejorar es la comunicación, tanto del entorno de trabajo interno (entre los miembros del equipo), cómo con la comunicación exterior. Pues bien es cierto que una mejor coordinación con el resto de equipos nos pudo haber ayudado muchísimo en el manejo de la incidencia previamente mencionada y en la ejecución del proyecto. 

Uno de los aspectos que atrasó igual el desarrollo del proyecto era la falta total de experiencia con las tecnologías involuctadas. Pues se tuvo que invertir bastante tiempo y hacer un esfuerzo muy grande para que todos nos familiarizáramos con el framework de Django y pudieramos movernos libremente por la aplicación.

En este proyecto se pudo apreciar muchísimo mejor la importancia de las herramientas y las estrategias involucradas en la elaboración de un proyecto grande. Por que pudimos observar que seguir una buena estrategia facilita mucho la organización del equipo, la asignación de tareas e incluso la elaboración y seguimiento de las mismas. Estrategias que nos sirven a todos para mantenernos en sincronía y que nos evita probelmas al ser varios los que estamos trabajando en un proyecto.

En esta ocasión pudimos sacarle mucho provecho a herramientas que habíamos utilizado con anterioridad pero que en esta ocasión demostraron ser especialmente útiles e increíblemente necesarias. Especialmente Github, que ofrece una inmensa variedad de opciones de organización y seguimiento de las tareas de desarrollo, cosa que mejoró la comunicación del equipo. Sin mencionar la importancia de herramientas como Codacy, Selenium y SonarCloud que son especialmente útiles por su habilidad de automatizar las pruebas, los reportes y por aumentar considerablemente la calidad de las aplicaciones con un esfuerzo relativamente ligero.

Creemos que este proyecto ha sido una buena oportunidad para adentrarnos mucho más en el contexto real de cómo sería llevar a cabo un proyecto tan grande, con múltiples equipos, múltiples cambios y múltiples apartados dentro de la misma. 

De acuerdo a las nuevas funcionalidades implementadas y a lo que nosotros mismos estuvimos viendo durante el proyecto, creemos tener algunas propuestas para la mejora de la aplicación a futuro:

- Permitir de que una votación pueda tener mútiples preguntas
- Permitir organizar las preguntas en cierto Orden
- Mejorar el sistema de autentificación para que no se tengan que crear múltiples usuarios, pero que se pueda votar con un toker único. 
 
Finalmente, queremos añadir que la realización del proyecto aporta mucha formación a todos los miembros involucrados en su realización y que está acorde al contenido de la asignatura. Aunque el equipo tuvo que hacer frente a tantos problemas que a veces sentíamos que nos sobrepasaban, creemos que todos y cada uno de nosotros tiene se lleva una muy valiosa lección de lo sucedido en este proyecto. Lo cual nos ha hecho aprender a lidiar con este mismo iipo de problemas e incluso organizarnos de tal forma que pudieramos evitar su acontecimiento. Creemos que el desempeño del equipo ha estado a la altura de la exigencia de la asignatura a pesar los problemas internos que tuvimos y en que nos afectaron en múltiples areas. Pues a pesar de las incidencias, el equipo encontró la forma de sobre pasar todos los problemas que tuvimos, aprendimos a evitar y manejar estos inconvencientes y se cumplieron con los requisitos de la asignatura.
