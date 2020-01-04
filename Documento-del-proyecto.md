### Resumen
Desde _Decide-Zapdos-Votación_ nos hemos enfrentado a la mejora del módulo de votación, tanto a la parte de interfaz de usuario como añadiendo nuevas funcionalidades que hemos considerado útiles. Estas mejoras funcionales potencian el uso de la plataforma ya que hacen más intuitiva la misma para el usuario como aportan soluciones a las necesidades que no estaban cubiertas anteriormente.

Hemos añadido una nueva interfaz de listado de votaciones, una nueva interfaz de creación de votaciones y preguntas para las mismas, la posibilidad de establecer una hora de inicio y fin de una votación, la opción de varias preguntas en una votación, y la opción de votación múltiple y la opción de clasificar por género al votante, con la opción de sexo en la votación.

Todo esto no hubiese sido posible sin la coordinación con los demás subsistemas de Decide-Zapdos.

**INDICADORES DEL PROYECTO**

| Miembro del equipo | Horas | Commits | LoC | Tests | Issues | Incremento |
|--------------------|-------|---------|-----|-------|--------|------------|
|[Rondán Domínguez, Lorenzo](https://github.com/LorenRD) | xxx | yyy | zzz | kkk | jjj | iii |
|[Rodriguez Romero, Alfonso Manuel](https://github.com/AlfonsoRodriguezRomero) | xxx | yyy | zzz | kkk | jjj | iii |
|[Hinojo García, Daniel](https://github.com/danielhingar) | xxx | yyy | zzz | kkk | jjj | iii |
|[Elena Fernández, Fco Javier](https://github.com/javierelena94) | xxx | yyy | zzz | kkk | jjj | iii |
|[Ángel Gonzalez, Alberto](https://github.com/Papelandrusca) | xxx | yyy | zzz | kkk | jjj | iii |


**INTEGRACIÓN CON OTROS EQUIPOS**
Durante el desarrollo del proyecto tanto por petición propia como por parte de los otros equipos nos hemos integrado con el fin de realizar exitosamente los incrementos identificados con:

* [Decide-Zapdos-Postprocesado](https://github.com/raurodmen1997/decide): Realización de las tareas de votación múltiple con diferentes pesos y varias preguntas en la misma votación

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

