Con la intención de facilitar la evaluación, el repositorio contendrá las pruebas, documentos, ficheros de configuración y cualquier otro archivo de interés para el proyecto. Con el objetivo de evitar la redundancia y optimizar el espacio, los binarios, ficheros de carácter temporal o generables a partir de otros elementos ya existentes, quedarán excluidos del mismo.

### Guía de cómo y cuándo hacer commits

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

### Usage model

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