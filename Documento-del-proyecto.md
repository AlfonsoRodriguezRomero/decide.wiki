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

### Conclusiones y trabajo futuro
Tras haber llegado a la finalización de este proyecto, podemos catalogar el mismo como una experiencia enriquecedora. Nos ha permitido ahondar ya no sólo en diferentes frameworks y tecnologías, sino en las habilidades y procesos que dan soporte a la ingeniería del software.

En primer lugar, destacamos el aprendizaje del uso de las distintas herramientas que hemos utilizado durante el desarrollo del proyecto. Hemos aprendido una forma de organización eficiente en **GitHub** , a desarrollar un proyecto con el framework de **Django** y a desplegar un proyecto en un servidor de aplicaciones como **Heroku** . También hemos podido explorar las habilidades que **Docker** nos brinda. En definitiva, un conjunto de herramientas que actualmente cuenta con relevancia en nuestro sector.

En segundo lugar, el factor humano. Hemos aprendido a desarrollar proyecto un software de dimensiones considerables, desarrollando competencias como la comunicación y coordinación. Ejemplo de ello es la creación de subgrupos con integrantes de cada módulo que reúne a personas encargadas de una funcionalidad común (como por ejemplo, la traducción, el diseño o la coordinación).

En tercer lugar, hemos aprendido a redactar la documentación sobre la gestión de un proyecto de desarrollo de software. Nos hemos percatado de la importancia de redactar unos procesos desde el principio, de establecer un marco común y unas pautas para llevar a cabo las diferentes tareas, como por ejemplo la Gestión de Incidencias. La documentación proporciona un punto de referencia al que acudir cuando no se sabe cómo actuar. Aumenta también la facilidad en la incorporación de nuevos miembros al entorno y se traduce en una organización eficiente a la hora de realizar cambios en el proyecto.

Por último, nos gustaría decir que por cuestiones temporales nos hemos visto forzados a limitar el número de mejoras. Dejamos propuesta la siguiente lista de mejoras, que en algún punto consideramos implementar, pero finalmente se descartaron por falta de tiempo:

* URL de votación configurable/personalizable
* Definición/Administración Votación Sí/No

