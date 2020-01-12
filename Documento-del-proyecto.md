### Resumen
Desde _Decide-Zapdos-Votación_ nos hemos enfrentado a la mejora del módulo de votación, tanto a la parte de interfaz de usuario como añadiendo nuevas funcionalidades que hemos considerado útiles. Estas mejoras funcionales potencian el uso de la plataforma ya que hacen más intuitiva la misma para el usuario como aportan soluciones a las necesidades que no estaban cubiertas anteriormente.

Hemos añadido una nueva interfaz de listado de votaciones, una nueva interfaz de creación de votaciones y preguntas para las mismas, la posibilidad de establecer una hora de inicio y fin de una votación, la opción de varias preguntas en una votación, y la opción de votación múltiple y la opción de clasificar por género al votante, con la opción de sexo en la votación.

Todo esto no hubiese sido posible sin la coordinación con los demás subsistemas de Decide-Zapdos.

**INDICADORES DEL PROYECTO**

| Miembro del equipo | Horas | Commits | LoC | Tests | Issues* | Incremento |
|--------------------|-------|---------|-----|-------|--------|------------|
|[Rondán Domínguez, Lorenzo](https://github.com/LorenRD) | 57 | 37 | 718 | 3 | 25 | Vistas de pregunta, fecha y hora programada de votación |
|[Rodriguez Romero, Alfonso Manuel](https://github.com/AlfonsoRodriguezRomero) | 46 | 35 | 169 | 3 | 1 | Varias preguntas en una votación |
|[Hinojo García, Daniel](https://github.com/danielhingar) | 55 | 9 | 450 | 5 | 4 | Mejora interfaz parte de votación, creación de formularios y nuevos métodos CRUD basados en formularios |
|[Elena Fernández, Fco Javier](https://github.com/javierelena94) | 38 | 2 | 30 | 1 | 1 | Votación por preferencia |
|[Ángel Gonzalez, Alberto](https://github.com/Papelandrusca) | 48 | 6 | 178 | 4 | 1 | Añadir campo escaños al modelo Question y añadir campo hombre/mujer al modelo QuestionOption |

(*) Corresponde al total de Issues creadas y resueltas.

**INTEGRACIÓN CON OTROS EQUIPOS**

Durante el desarrollo del proyecto tanto por petición propia como por parte de los otros equipos nos hemos integrado con el fin de realizar exitosamente los incrementos identificados con:

* [Decide-Zapdos-Postprocesado](https://github.com/raurodmen1997/decide): Realización de las tareas de votación múltiple con diferentes pesos y varias preguntas en la misma votación


* [Decide-Zapdos-Censo](https://github.com/pedcobram/decide): Desde Censo se nos solicitó implementar un método que devolviese todas las preguntas del sistema. [Acuerdo de integración](https://drive.google.com/open?id=1FyGYzjGfEtxb0tjgtL2ZSVR8ZrsKhw3c)

### Descripción del sistema


Empezaremos hablando de la arquitectura de nuestro sistema desarrollado, el cual se ha construido usando el framework de django siguiendo un patrón de modelo-vista-templates. Además se usa **django rest framework**, que nos permite crear una api de forma sencilla. Por otro lado, usamos como base de datos Postgres cuyo sistema de gestión de datos es relacional orientada a objetos, aunque django nos permite usar otras bases de datos como son mysql o sql. También hay que especificar que el sistema de decide está compuesto por diferentes módulos independientes los cuales funcionan independientemente y se conectan mediante llamadas a la api. Los módulos son los siguientes: base, auth, census,  voting, booth,  mixnet,  store,  postproc y visualizer.
El lenguaje de programación empleado para el sistema es python aunque podría usarse otras alternativas como java. Django nos provee de plantillas genéricas para renderizar las vistas y así liberarnos de esta parte,  aunque también nos permite incluir templates escritos en django u otros frameworks enfocados en la parte de front-end tales como vue js, angularjs, react..En el caso de decide, a parte de las vistas genéricas también se incluye el framework vue js para dar un mejor acabado.

Desde el punto de vista funcional nuestro módulo **voting** es el encargado de crear las votaciones, así como las preguntas que se incluirán en la mismas. Por otro lado, también es responsable de “abrir” una votación lo que significa que a partir de ese momento puede realizarse las votaciones, también puede cerrar una votación cuyo resultado es el opuesto a abrir y por último se puede hacer un ‘recuento’ cuya acción permite pasar los datos a postprocesado. Cómo última funcionalidad cabe destacar que se encarga de asociar las autorizaciones para restringir qué usuarios pueden realizar las acciones anteriores.

El módulo voting está estrechamente relacionado con dos módulos, los cuales son booth y postproc. Empezaremos explicando la relación que mantiene con el módulo booth y es que dependiendo de cómo se cree una votación tendrá repercusiones a la hora de presentarse en la cabina de una forma u otra para que el usuario pueda votar. Es decir, si tenemos una votación con respuesta por prioridad la cabina tiene la responsabilidad de saber que se trata de una votación de dicho tipo y permitir al usuario  asignar unos pesos a las distintas respuestas. Por otro lado, la relación que guarda con **postproc** es secuencial ya que si la votación se ve alterada añadiendo una mejora que afecte a cómo el usuario vota, tiene que reflejarse en cabina y por consecuente también afectará al procesamiento de los datos ya que por ejemplo no es lo mismo hacer un recuento de una votación simple que de una votación múltiple en la que el usuario puede marcar varias respuestas. En última instancia, también se pusieron en contacto el módulo de **censo** para colaborar y sabiendo que teníamos un margen suficiente aceptamos, el grupo de censo necesitaba tener recogidas todas las preguntas creadas en la votaciones para poder ser tratadas en un incremento desarrollado por ellos mismos.

Por último, las mejoras introducida por nuestro grupo son las siguientes: ___mejora de la interfaz de votación___ para que resulte más fácil y cómodo el proceso que puede realizar con las votaciones lo que engloba crear diferentes vistas para crear, eliminar, editar y listar. Por otro lado, se ha añadido una nueva funcionalidad que permite ___programar la hora en la que queremos dar comienzo la votación y cuando queremos que termine___. También se ha añadido un nuevo campo en las respuestas de una pregunta con el que podemos definir si un ___candidato es hombre o mujer___ ya que este dato se recoge en el procesamiento para saber si se cumple las medidas establecidas en los requisitos. Otra funcionalidad añadida ha sido la posibilidad de ___agregar varias preguntas___ en una misma votación y así tener que ahorrarnos el proceso de crear dos votaciones diferentes para temas relacionados. También se ha añadido un campo para saber cuál es el ___total de escaños___ ya que es un dato que necesitaba el módulo de prosprocesado  y también se ha añadido la funcionalidad para ___configurar las url___ .Por último, se ha decidido incrementar el tipo de votaciones añadiendo la posibilidad de crear votaciones cuyas ___respuestas tenga una preferencia___.



### Visión global del proceso de desarrollo


Para el correcto desarrollo del proyecto de la asignatura, tomamos como principales entregables los 3 milestones principales (M1, M2, M3). En la reunión para la identificación de cambios y para la posterior asignación de estos cambios a los respectivos miembros del equipo. Estos cambios son válidos para todos los milestones y deben desarrollarse de tal manera que para el M3 todos los cambios estén implementados de manera funcional y correcta.

La base de la organización que hemos considerado, implica la asignación de un solo incremento funcional a cada uno de los miembros que componen el grupo. Para esta asignación contamos con mas incrementos funcionales definidos que los miembros que conforman el equipo. Puesto que hay mas incrementos que miembros del equipo de desarrollo, un miembro responsable de una tarea puede abandonar su tarea, con previo aviso a los integrantes del equipo, y escoger otro de los incrementos (o tareas) que hay definidos. Estos incrementos “sobrantes” serán destinados a los integrantes cuyas líneas de código o implicación no sean suficientes. 

La asignación de una tarea no implica que el único interesado en esa tarea será el miembro al que se le fue asignada, solo implica que el miembro del equipo al que se le asignó esa tarea es el responsable final del correcto funcionamiento de la misma. Como ya se mencionó en el acta de constitución del equipo de desarrollo, todos los miembros del equipo de desarrollo deben prestar ayuda al resto de miembros si así fuera necesario, pudiendo dedicar tiempo a tareas que no son las que uno tiene asignadas.

A continuación se presentan los incrementos de las que es responsable cada miembro del equipo:
- __Interfaz mas amigable e intuitiva:__ Daniel Hinojo García
- __Votación con preferencia (definir ordenación):__ Francisco Javier Elena 
- __Varias preguntas en una misma votación:__ Alfonso
- __Añadir campo hombre/mujer:__ Alberto Ángel González
- __Añadir fin programado a una votación:__ Lorenzo

El encargado de cada incremento tiene que velar por la finalización del incremento dentro de los plazos establecidos, pero no es el único que puede trabajar en él. De esta manera, los miembros con mas carga podrán realizar más trabajo si es necesario.

Las asignaciones se han realizado mediante consenso entre todos los miembros del grupo, teniendo así el asignado la posibilidad tanto de elegir tarea como de rechazar una tarea con la que no esté de acuerdo o no esté muy familiarizado con ese tipo de implementación y prefiera otra. Las tareas pueden rechazarse por diversos motivos, pero no es recomendable esta práctica puesto que puede afectar a la organización general del equipo o causar un desbalance entre carga de cada uno de los miembros. Cada miembro del equipo tiene que tener asignada al menos una tarea que corresponda a un incremento funcional.

En cuanto a la documentación del proyecto, todos los miembros del equipo son responsables de tener esta documentación finalizada, revisada y validada a tiempo para su entrega. La documentación se considerará responsabilidad de todos los miembros, aunque cada miembro tiene asignada una parte de la misma para facilitar la organización y la realización del trabajo. Una vez que se finaliza una tarea de documentación asignada a un miembro, los demás integrantes del equipo deben revisarla con el fin de detectar posibles errores para su posterior corrección.

Puede consultarse en el Diario de equipo la lista de incidencias y el cómputo de horas desglosadas por miembro.

### Entorno de desarrollo

En _Decide-Zapdos-Votación_ se ha trabajado de una única forma, siempre se ha trabajado en local para las tareas de desarrollo, usando el sistema operativo **UBUNTU 16.04** cada uno de sus miembros, ya bien en una máquina virtual o mediante una partición de disco duro, a elección de cada uno.

**PASOS PARA EJECUTAR DECIDE EN DESARROLLO**

Para configurar el proyecto, podremos crearnos un fichero _local_settings.py_ basado en el
_local_settings.example.py_, donde podremos configurar la ruta de nuestras apps o escoger que módulos
ejecutar.

Una vez hecho esto, será necesario instalar las dependencias del proyecto, las cuales están en el fichero
_requirements.txt_:

`pip install -r requirements.txt`

Tras esto tendremos que crearnos nuestra base de datos con postgres:

`sudo su - postgres`

`psql -c "create user decide with password 'decide'"`

`psql -c "create database decide owner decide"`

Entramos en la carpeta del proyecto (cd decide) y realizamos la primera migración para preparar la base de
datos que utilizaremos:

`./manage.py migrate`

`./manage.py createsuperuser`

Por último, ya podremos ejecutar el módulos o módulos seleccionados en la configuración de la siguiente
manera:

`./manage.py runserver`

### Gestión de incidencias

Para la gestión de incidencias decidimos seguir la siguiente estrategia. Para las incidencias internas, usamos la herramienta que nos ofrecía Github, más concretamente utilizamos el tablero de nuestro repositorio, es decir, el que habíamos forkeado del repositorio común de grupo Zapdos. El primer paso fue establecer una plantilla para que todas las incidencias siguieran la misma estructura, donde primeramente había que diferenciar entre petición o bug. 

Si la evidencia que queríamos crear consistía en una petición, había que especificar un título con el que identificar rápidamente lo que se estaba solicitando. Además, debíamos escribir una descripción detallada de la petición en cuestión y añadir una propuesta de solución. Una vez definido todo lo anterior, se asignaba a un responsable dentro de nuestro grupo de votación y se añadía una etiqueta que especificará el tipo de incidencia más allá de bug o petición. También se agregaba una etiqueta especificando la prioridad de la incidencia la cual podía ser alta, media o baja.

Si la incidencia consistía en un bug la plantilla debía ser rellenada con un título al igual que en las peticiones, además se incluía una descripción de cómo se produjo dicho bug para así poder ser replicado por algún otro miembro responsable de dicha incidencia. Por otro parte, debía incluirse los parámetros de configuración con los cuales sucedió la susodicha. Del mismo modo que en las peticiones, los bug debían ser asignado a un miembro que fuese responsable de la misma y el autor de la incidencia debía proponer una solución que estuviese encaminada en hallar la resolución. 

Al crear una incidencia en ambos casos, se establecía un estado de abierto en el cual la incidencia no había sido resuelta y se está procediendo a resolver. Una vez solventada, debía añadirse dentro de la incidencia cuál fue la solución y cerrarla para que todos los miembro pudieran ser conocedores de dicho estado y que pudiese ser consultada en caso de que se produjese el mismo problema.

Link incidencias internas: https://github.com/AlfonsoRodriguezRomero/decide/issues

Para la incidencias externas, la estrategia a seguir estaba muy relacionada con la estrategia de las incidencias internas de nuestro grupo ya que usamos una plantilla similar, en la que además se especificaba al grupo al que iba dirigido dicha incidencia.

Los pasos a seguir para crear una incidencia son los siguientes: primero abrir el  repositorio en el cual queramos crearla, dependiendo si es interna o externa. Una vez en el repositorio, pulsamos sobre la pestaña de issues y le damos al botón ‘New issue’. Después de esto, podremos ver que tenemos añadida una plantilla y solo tendremos que pulsar en ‘Get Started’ para proceder a rellenar dicha plantilla como indicamos anteriormente. Una vez se hayan completado todos los apartados sólo tendremos que pulsar en ‘Submit’ y ya estaría publicada nuestra incidencia. Esto deberemos hacerlo cuando tengamos un problema que no podamos resolver, cuando nos encontremos con un bug de algo que debería funcionar pero en dicho caso está dando algún problema, cuando necesitemos alguna información o código o ante cualquier otra petición que requiera de colaboración.

Una incidencia concreta de nuestro grupo fue por ejemplo cuando tuvimos un problema en el proceso de integración continua, que era el causante de no poder desplegar la aplicación en heroku. Para ellos se inició un proceso de incidencia, el cual comenzó con la creación de la misma por parte de Alfonso. Primero rellenó la plantilla antes descrita, especificando que se trataba de un bug y añadiendo una descripción para saber cuando se producía dicho bug. Además se adjuntó la traza de travis en la que se podía observar el fallo y se añadió una posible solución. Esta incidencia fue asignada a todo el grupo debido a su importancia ya que era una parte imprescindible del proyecto y se le adjudicó la tarjeta bug. Después de ser publicada, le llegó una notificación a todos los miembro para ser informados y se procedió a intentar resolverla. Una vez se supo cuál había sido el problema, se procedió a añadir la resolución en la incidencia la cual fue eliminar el fichero local_settings.py de la rama master, debido a que dicho fichero sobreescribe lo que aparezca en settings.py. Por último, se publicó la resolución y se cerró la incidencia.

Link de la incidencia del ejemplo: https://github.com/AlfonsoRodriguezRomero/decide/issues/12

### Gestión del código fuente

Con la intención de facilitar la evaluación, el repositorio contendrá las pruebas, documentos, ficheros de configuración y cualquier otro archivo de interés para el proyecto. Con el objetivo de evitar la redundancia y optimizar el espacio, los binarios, ficheros de carácter temporal o generables a partir de otros elementos ya existentes, quedarán excluidos del mismo.

**GUÍA DE CÓMO Y CUÁNDO HACER COMMITS**

#### Para realizar un commit

Con el objetivo de llevar a cabo la operación de un commit, se recomienda cumplir las siguientes reglas:

* Un commit debe tener cambios sobre una tarea que haya sido realizada con éxito, ya sea la implementación de una funcionalidad nueva o la mejora de otra, para así no presentar un estorbo a los demás compañeros para sus correspondientes tareas.

* Los mensajes que acompañen a los commits deben ser cortos, aunque descriptivos para orientar a los demás compañeros sobre la mejora, el cambio o la agregación del nuevo elemento. Más abajo se puede leer una plantilla que sirve de guía.

* Cualquiera que desee subir un commit, deberá hacerlo en su propia rama, creada previamente para cada miembro del equipo de desarrollo, nunca a develop o a master. Únicamente cuando sea seguro que la rama no contiene nada perjudicial, como un error de funcionalidad o de código, se podrá subir su contenido a develop mediante un merge.  

* Únicamente el coordinador tiene la autoridad para subir el contenido nuevo de la rama develop a master, pero si y sólo si los cambios realizados consistan en agregaciones o mejoras, nunca si contienen errores de carácter funcional. 

#### Plantilla del commit <sup>1, 2</sup>

Título: Debe ser precedido por el nombre de la tarea que corresponde y luego el estado en el que se halle ésta.
Descripción: Se mencionan los ficheros cambiados, además de las razones de estos mismos cambios.
Pie: Aquí se puede añadir un pequeño comentario extra y optativo que aporte información de otros intereses, como sobre la relación de este commits respecto a la tarea realizada o a otras si así se desea. 
Cabe mencionar que las palabras claves usadas “Título”, “Descripción” y “Pie” sirven únicamente para orientar y no está pensado que aparezcan en el contenido de los commits, salvo en casos especiales que sea referentes a otros conceptos.

**USAGE MODEL**

#### Gestión de ramas

En el repositorio se almacenan dos ramas principales, además de una rama para cada miembro del equipo de desarrollo con el objetivo de subir sus commits:

- ___master___: Rama en la que se encuentra todo el código desplegable que haya superado las pruebas tanto específicas como de integración si las hubiera. Solo el coordinador tendrá permiso para poder hacer commit en esta rama.
- ___develop___: Rama común a todos los miembros que agrupa el conjunto de iteraciones funcionales a desarrollar. En ella se realizarán las pruebas de integración y específicas previo paso a la rama master. Todos los miembros podrán hacer commit en esta rama.
- ___alberto-develop___: Rama en la que el miembro del equipo de desarrollo Alberto Ángel González sube sus commits.
- ___javi-develop___: Rama en la que el miembro del equipo de desarrollo Francisco Javier Elena Fernández sube sus commits.
- ___daniel-develop___: Rama en la que el miembro del equipo de desarrollo Daniel Hinojo García sube sus commits.
- ___alfonso-develop___: Rama en la que el miembro del equipo de desarrollo Alfonso Manuel Rodríguez Romero sube sus commits.
- ___loren-develop___: Rama en la que el miembro del equipo de desarrollo Lorenzo Domínguez Rondán sube sus commits.

Las últimas ramas, aquellas que corresponden a la participación de cada miembro del equipo en el proyecto, son creadas mediante un branch de la rama develop. A pesar de que en este documento ya se han dictado las directrices para subir cambios a las ramas, cada miembro será libre de manipular la suya propia, siempre y cuando no unan ninguna de éstas con la de develop o la de master en un estado comprometido o sin el permiso del coordinador. 

Política de realización de merge
Cualquier miembro del equipo que quiera realizar merge deberá notificar previamente al resto del equipo, y deberá ajustarse a las condiciones definidas a continuación:

* Ramas de acceso no restringido

Generalmente, se realizará merge desde una rama de funcionalidad a la rama develop únicamente cuando la iteración funcional a la que esta hace referencia haya sido implementada con éxito. No obstante, existen ciertas excepciones a la anterior regla:
1. Un miembro del equipo necesita una funcionalidad implementada de una iteración funcional no completada.
2. El coordinador requiere realizar un merge con el repositorio en común, con el objetivo de sincronizar cambios de otros subsistemas.

En ambos casos, se deberá comprobar con anterioridad que no existen errores que impidan la compilación y/o ejecución del código.
Respecto a la realización de merge desde la rama develop a las funcionales, los miembros podrán traer los cambios siempre y cuando se requiera de una funcionalidad existente en esta última. En este caso se corre riesgo de bajar algún error en el código, aunque para eso mismo está pensada la regla de no subir nada defectuoso. 

* Ramas de acceso restringido

No se recomienda que ningún miembro del equipo de desarrollo modifique en algún sentido la versión del proyecto contenida en otra rama que no sea la suya asignada.
La realización de operaciones en las que intervengan las ramas master son competencia única del coordinador del equipo.
El flujo de realización de merge entre las ramas master y develop solamente deberá ocurrir cuando los tests hayan sido superados en la rama origen. Esto es, sin importar el sentido de realización de la operación, se deberán superar todos los tests tanto específicos como de integración si los hubiese. Es más, cualquier merge hacia la rama master deberá haber sido testeado previa consolidación del mismo.

<sup>1</sup> Esta plantilla es una versión adaptada de la que se puede encontrar en la sección _¿Cómo y cuándo hacer commit?_ del [Tema 3: Gestión del código fuente](https://hdvirtual.us.es/discovirt/index.php/s/x4R65cEHdeHrJoj#pdfviewer) (Diapositiva 57)
<sup>2</sup> Esta plantilla también es una versión adaptada de la guía [_Karma - Git Commit Msg_](http://karma-runner.github.io/0.10/dev/git-commit-msg.html)

### Gestión de la construcción e integración continua

**PROCESO DE INTEGRACIÓN CONTINUA Y HERRAMIENTAS**

Para la construcción e integración continua, en _Decide-Zapdos-Votación_ hemos decidido utilizar _Travis CI_ integrado con _Codacy_ mediante la variable `CODACY_PROJECT_TOKEN` definida en la configuración de _Travis CI_.

Para la integración de _Travis CI_ en el proyecto de _Decide-Zapdos-Votación_ se ha utilizado la cuenta de _travis-ci.org_ del miembro del equipo Alfonso Manuel Rodríguez Romero, que ha conectado su cuenta de GitHub con dicha herramienta, debido a que el repositorio usado por el equipo pertenece a la cuenta de dicho integrante.

El equipo ha decidido que sólo se integrará con _Travis CI_ el contenido de la rama _master_, debido a que en ella se encuentra configurado correctamente el archivo _settings.py_ con la información para que se pueda desplegar en _Heroku_.
Cada vez que se realice un commit en la rama _master_, _Travis CI_ podrá detectar dicho commit y realizará una _build_ utilizando el archivo _travis.yml_, configurado según lo acordado anteriormente.

**INDICADORES DE CALIDAD**

Para que se considere que el código realizado es de calidad, la _build_ realizada por _Travis CI_ debe señalar el resultado _passed_ y en _Codacy_ debe tener un 70% de aprobación en _Codacy_.

### Gestión de liberaciones, despliegue y entregas

**PROCESO PARA LAS LIBERACIONES, DESPLIEGUE Y ENTREGAS**

El equipo de _Decide-Zapdos-Votación_ ha decidido que se usará la rama _master_ para reunir antes de los _milestones_ el trabajo realizado por los integrantes del equipo en la rama _develop_ así como en sus ramas hijas, cada una utilizada por un miembro desarrollador.

Antes de realizar el _merge_ en la rama _master_ se deberá decidir si los cambios se suben a la misma o si se dejan en la rama original, debido a que tal vez existan tareas que no se puedan completar por diversos motivos o que su integración con el resto no esté totalmente definida.

De esta manera, previamente al _milestone_ definitivo, se han decidido fechas para la finalización de las tareas del proyecto, siendo estas el lunes 6 de enero para las funcionalidades y el domingo 12 de enero para los documentos y los tests.

El despliegue de la aplicación se hace en _Heroku_ a través de _Travis CI_, utilizando solamente el contenido de la rama _master_. La aplicación de _Heroku_ se encuentra en la dirección https://decide-zapdos-votacion.herokuapp.com/admin, desde la cual se puede acceder usando el usuario “decide” y la contraseña “passdecide”

**POLÍTICA DE NOMBRADO E IDENTIFICACIÓN DE LOS ENTREGABLES**

_Decide-Zapdos-Votación_ ha decidido utilizar el siguiente formato para el nombrado de los entregables: ` decide-zapdos-votacion-YYYY-vX.Z `

•	YYYY indica el año de liberación del entregable.
•	vX.Z indica la versión del entregable, siendo X el _milestone_ y Z los cambios de carácter medio.

Un ejemplo de formato podría ser `decide-zapdos-votacion-2019-v3.0`, siendo este el entregable realizado en el año 2019 para el _milestone_ 3.

**LICENCIAS**

El proyecto del que hereda usa la licencia de _GNU Affero General Public License v3.0_, no se ha usado ningún otro componente que necesite licencia en el proyecto.

### Ejercicio de propuesta de cambio
Se va a describir el proceso de realización de la tarea _Añadir fin/inicio programado a votación_, tarea que se ha realizado con anterioridad.

**Paso 1: Abrir la incidencia correspondiente**

Para empezar, debemos abrir una incidencia que refleje la necesidad de un cambio en el sistema, tal y como se refleja en la Figura 1. Esta debe ser clara y seguir el formato establecido en [Plantilla de Incidencias internas](https://github.com/AlfonsoRodriguezRomero/decide/issues/new?assignees=&labels=&template=issue-template.md&title=%5BBUG%2FREQUEST%5D+-++TITLE).

![](https://i.imgur.com/FC53QMk.png)
_Figura 1 : Creación de incidencias_

Una vez abierta la incidencia se le asignará a un miembro del equipo (Figura 2), se le pondrán las etiquetas oportunas (Figura 3), y se le asignará la incidencia al proyecto (Figura 4).

![](https://i.imgur.com/3CKsOCj.png)

_Figura 2: Asignación de miembros_


![](https://i.imgur.com/4wglYzK.png)

_Figura 3: Asignación de etiquetas_


![](https://i.imgur.com/Agj3A5P.png)

_Figura 4: Asignación de proyecto_


**Paso 2: Aceptación y comienzo de la incidencia**

Una vez creada la incidencia esta se incorpora automáticamente al _product backlog_ (Columna TO-DO) (Figura 5). 

![](https://i.imgur.com/Ye27gzy.png)

_Figura 5: Tablero de proyecto_


Una vez el desarrollador empiece la tarea deberá moverla a la columna _Work in progress_ (Figura 6).

![](https://i.imgur.com/ztKteIU.png)

_Figura 6: WIP_

**Paso 3: Resolución**

Para proceder a resolver la incidencia, el asignado deberá descargarse la última versión de la rama _develop_ mediante:

`$ git pull origin develop`

Una vez descargado la ultima versión de esta rama deberá crearse una nueva rama para su desarrollo mediante:

`$ git checkout -b loren-develop`

`$ git push origin loren-develop`

Ahora, el encargado está preparado para comenzar a cambiar el código necesario para resolver la incidencia. Para ello usará Atom, el entorno de desarrollo configurado por defecto en nuestra máquina virtual, visible en la Figura 7. En este caso específico, se harán los cambios necesarios para traducir al completo el archivo _models.py_:

![](https://i.imgur.com/0GaV23l.png)

_Figura 7: Atom_


Una vez se haya probado que la incidencia está realizada y funciona correctamente el encargado ahora subirá a su rama los cambios mediante la realización de un commit. Para ello, se seguirá la plantilla definida en Guía de los commits así como las directrices allí marcadas. Se ejecutarán entonces los siguientes comandos:

```
$ git add . (Añade a stage todos los cambios)
$ git commit
$ git push
```

A continuación estos cambios se incluirán en la rama _develop_ global donde está trabajando todo el grupo:

```
$ git merge develop (resuelve conflictos si los hay)
$ git checkout develop
```

**Paso 4: Cierre de la incidencia**

Una vez resuelta la incidencia, el encargado deberá cerrar la incidencia (Figura 8). Una vez cerrada la incidencia se moverá a la columna _DONE_ automaticamente y ya se dará por concluida la misma (Figura 9).

![](https://i.imgur.com/CioU3WG.png)

_Figura 8: Estado incidencia_


![](https://i.imgur.com/GkwbZDL.png)

_Figura 9: Incidencia cerrada_

### Conclusiones y trabajo futuro
Tras haber llegado a la finalización de este proyecto, podemos catalogar el mismo como una experiencia enriquecedora. Nos ha permitido ahondar ya no sólo en diferentes frameworks y tecnologías, sino en las habilidades y procesos que dan soporte a la ingeniería del software.

En primer lugar, destacamos el aprendizaje del uso de las distintas herramientas que hemos utilizado durante el desarrollo del proyecto. Hemos aprendido una forma de organización eficiente en **GitHub** , a desarrollar un proyecto con el framework de **Django** y a desplegar un proyecto en un servidor de aplicaciones como **Heroku** . También hemos podido explorar las habilidades que **Docker** nos brinda. En definitiva, un conjunto de herramientas que actualmente cuenta con relevancia en nuestro sector.

En segundo lugar, el factor humano. Hemos aprendido a desarrollar proyecto un software de dimensiones considerables, desarrollando competencias como la comunicación y coordinación. Ejemplo de ello es la creación de subgrupos con integrantes de cada módulo que reúne a personas encargadas de una funcionalidad común (como por ejemplo, la traducción, el diseño o la coordinación).

En tercer lugar, hemos aprendido a redactar la documentación sobre la gestión de un proyecto de desarrollo de software. Nos hemos percatado de la importancia de redactar unos procesos desde el principio, de establecer un marco común y unas pautas para llevar a cabo las diferentes tareas, como por ejemplo la Gestión de Incidencias. La documentación proporciona un punto de referencia al que acudir cuando no se sabe cómo actuar. Aumenta también la facilidad en la incorporación de nuevos miembros al entorno y se traduce en una organización eficiente a la hora de realizar cambios en el proyecto.

Por último, nos gustaría decir que por cuestiones temporales nos hemos visto forzados a limitar el número de mejoras. Dejamos propuesta la siguiente lista de mejoras, que en algún punto consideramos implementar, pero finalmente se descartaron por falta de tiempo:

* URL de votación configurable/personalizable
* Definición/Administración Votación Sí/No

