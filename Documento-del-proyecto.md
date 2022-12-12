### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Cano Gómez, Carlos](https://github.com/carloscg00) | hh | XX | YY | ZZ | II | Implementación de la funcionalidad recuento Borda, así como sus pruebas correspondientes. 
[Martín Núñez, Ángel](https://github.com/angmarnun1) | hh | XX | YY | ZZ | II | Implentación de la funcionalidad de votaciones con varias preguntas y sus respectivos tests.
[Mendoza Matos, Sergio Eduardo](https://github.com/sergiomdza) | hh | XX | YY | ZZ | II | Descripción breve
[Pastor Fernández, Ginés](https://github.com/Ginpasfer) | hh | XX | YY | ZZ | II | Implementación de la funcionalidad Ley Dhont y método Imperiali, así como sus pruebas correspondientes.


**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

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

## Resumen ejecutivo (800 palabras aproximadamente)
La labor de nuestro equipo consiste en ofrecer funcionalidades relacionadas al postprocesado de una votación. Mediante el postprocesado se busca evaluar los resultados de una votación y asignarle una puntuación al resultado final, según el tipo de postprocesado que se haya escogido. El trabajo se ha dividido en 3 partes, en las que cada miembro implementa un tipo de postprocesado, de orma que habrá varias maneras de tratar las puntuaciones asociadas a las votaciones, pudiendo dar lugar a diferentes puntuaciones dependiendo del método que se escoja. Las funcionalidades implementadas son las siguientes:

* **Ley d'Hont**: este método consiste en dividir los resultados obtenidos en cada una de las opciones y el número de escaños asignados a esa opción más uno. Reparte los escaños dentro de una circunscripción de manera proporcional. Para cada escaño a asignar, se calcula el cociente de cada opción, y a los cocientes más altos serán aquellos a los que se le asigne un escaño. Este sistema es el utilizado en las elecciones políticas en España para contar los escaños de cada partido.

* **Múltiples preguntas**: Se decidió ofrecer una propuesta que permitiese realizar votaciones con más de una pregunta. En un principio, el trabajo solo soportaba una votación para una pregunta de la que se realizaba el postprocesado tras el recuento. Gracias al nuevo método implementado, será posible realizar votaciones con más de una pregunta y posteriormente postprocesar los resultados y ordenarlos de mayor a menor.

* **Método Imperiali**: Método de postprocesado de una votación que se utilizó en Italia, entre los años 1956 y 1991. Este método consiste en aplicar una fórmula que se utiliza en los sistemas de representación proporcional con el fin de representar el número de votos requeridos para obtener un escaño. Si se elige un número “n” de escaños y se recogen “m” votos válidos, se establece un cociente ‘q’ que servirá para repartir los votos. Este cociente se calcula de la siguiente manera: “q = m / (n+2)”, aproximando el resultado al entero más próximo. Por lo que de esta manera se hará un reparto de escaños en cuanto a la cantidad de votos recibidos por cada candidato, siendo el número de escaños el cociente de dividir el número de votos entre ‘q’. Además, si al hacer el reparto de escaños todavía queda alguno que no se le haya asignado a ningún partido, este se asignará por el método del resto mayor; en este método se le asigna el escaño al partido que más votos residuo tenga, siendo votos residuo el resto de dividir el número de votos entre ‘q’.

### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.
  

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Para la realización del proyecto, de decidió realizar una integración junto a otros dos grupos. De esta forma, se opta por un proyecto part.  

Para dicha integración se creó una organización dentro de GitHub, desde la cual partirían los tres repositorios de los grupos y el repositorio final donde se integraría todo.  

La estructura tomada para el desarrollo consiste en un fork desde el repositorio proporcionado de decide y, desde este, otros tres forks correspondientes a cada uno de los distintos grupos.  

Para comunicarnos, tanto dentro de un mismo grupo, como entre los diferentes grupos, se han utilizado las herramientas WhatsApp y Discord, dos aplicaciones que todos los integrantes del proyecto conocían a la perfección y que, por tanto, han agilizado los procesos de comunicación.  

En cuanto la estructura de commits, los grupos se pusieron de acuerdo entre ellos para mantener una línea similar. En nuestro caso, se ha utilizado un titulo con el nombre de la tarea para que el resto de miembros del grupo conocieran fácilmente que encontrarían en dicho commit. Por otro lado, en otro de los grupos, además del título, han desarrollado una breve descripción.  

Así mismo, los grupos han contado con la Wiki de GitHub para realizar la documentación. Para ello, todos han seguido unas plantillas proporcionadas en la que se debía incluir una portada que agilizara el reconocimiento del equipo, el documento del proyecto que debía explicar, entre otras cosas, las funcionalidades al detalle, el proceso de desarrollo y el entorno preparado, y un diario de equipo donde se iban detallando las actas realizadas.  

Además de las herramientas ya mencionadas, se han utilizado otras que facilitaran el seguimiento y desarrollo del proyecto, quedando la mayoría de estas en común con el resto de grupos:  

* **Codacy/SonarCloud**: es una plataforma que se utiliza para qrealizar análisis automáticos del código de nuestros programas. Su uso ha ayudado al cumplimiento de buenas prácticas y a no aumentar la deuda técnica del proyecto.
* **LiveShare**: es una extensión de Visual Studio Code que permite trabajar varias personas al mismo tiempo sobre la misma rama y compartiendo una única consola. Aunque mayoritariamente se ha trabajado individualmente, su uso ha evitado la aparición de incompatibilidades varias veces.
* **GitFame**: es una herramienta utilizada para llevar un recuento de las contribuciones de cada uno de los colaboradores en Git. Gracias a su comando, desde la propia consola del IDE se puede comprobar cuantas líneas de código y cuantos commits (entre otras cosas) ha realizado cada participante. Su uso, por tanto, ha ayudado a conocer cual iba siendo el progreso de cada uno de los miembros del grupo.
* **Clockify**: es una herramienta que permite medir el tiempo dedicado a cada tarea. Su uso ha permitido llevar un control de las horas invertidas en el proyecto de cada uno de los miembros y, por tanto, un seguimiento de que todos los participantes trabajaran por igual.  

Para la implementación de las funcionalidades añadidas, hemos seguido los siguientes pasos:  
1. Se crea la issue en GitHub y se le añade a la persona correspondiente.
2. Una vez la persona asignada se ponga a trabajar en la tarea, debe crear la rama y mover en el tablero kanban la tarea a In Progress. 
3. Una vez finalizada la tarea, el integrante debe subir los commits a su rama y realizar una pull request a la rama develop.
4. Un integrante diferente al autor debe revisar la pull request y este, o el propio autor con el visto bueno del revisor, hacer el merge hacia la rama develop.
5. Tras esto, el desarrollador debe mover su tarea a Done y cerrar la issue.


### Entorno de desarrollo (800 palabras aproximadamente)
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
![archivo local_settings.py de ejemplo](https://ibb.co/BGkvK7g)

9. Corremos el proyecto para comprobar que todo ha funcionado:  
`./manage.py runserver`

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.
  

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega
