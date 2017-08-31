Para identificar los escenarios de calidad se seguirá la siguiente estructura:

1. Fuente del estímulo: quien o que genera el estímulo. 
2. Estímulo: lo que se quiere llevar a cabo.
3. Entorno: condiciones dentro de las cuales se presenta el estímulo.
4. Artefacto: parte del sistema que recibe el estímulo.
5. Respuesta: actividad que ocurre luego de la llegada del estímulo.
6. Medida de la Respuesta: criterio para testear el requerimiento.
7. Atributo de calidad afectado: Atributo de calidad relacionado con el escenario.

**EJEMPLOS.**

Escenario de flexibilidad:

“El desarrollador quiere realizar unas modificaciones en el sistema/producto antes de su versión final"

1. Fuente: Desarrollador.
2. Estímulo: Modificaciones en el proyecto.
3. Entorno: Sistema casi finalizado (aun en etapa de desarrollo).
4. Artefacto: Código.
5. Respuesta: Cambios realizados sin excesiva dificultad y sin efectos secundarios.
6. Medida de la Respuesta: Los cambios deben hacerse en el menor tiempo posible.
7. Atributo de calidad afectado: ATR001.

Escenario de Modificabilidad

El sistema debe estar abierto a la hora de realizar cambios en el código y métodos de los que se compone, sin perjudicar la funcionalidad que este ya posee.

1. Fuente: Agregar o Modificar Código.
2. Estímulo: cambio de versión del código.
3. Entorno: Explotación.
4. Artefacto: Sistema.
5. Respuesta: Actualización del código del sistema.
6. Medida de la Respuesta: numero de paquetes procesados con el nuevo código.
7. Atributo de calidad afectado: ATR002.

Escenario de Rendimiento

El sistema deberá facilitar un mínimo de información al mes, con la finalidad de que los usuarios no dejen de utilizar el portal por falta de información.

1. Fuente: Actualización de la información.
2. Estímulo: Actividad en la pagina web.
3. Entorno: Explotación.
4. Artefacto: Pagina web.
5. Respuesta: Se incrementa el numero de visitas e interacción en la página.
6. Medida de la Respuesta: numero de visitas a la página.
7. Atributo de calidad afectado: ATR003.

Escenario de Testabilidad

El sistema deberá facilitar la realización de pruebas sobre si los cálculos de los datos estadísticos realizados por los códigos son correctos, o de si la información obtenida es veraz.

1. Fuente: Operaciones de pruebas.
2. Estímulo: Operaciones de comunicación de datos .
3. Entorno: Explotación.
4. Artefacto: Pagina web y servidor.
5. Respuesta: log con los cálculos realizados sobre los datos.
6. Medida de la Respuesta: es posible trazar las operaciones relacionadas con los cálculos.
7. Atributo de calidad afectado: ATR004.

Escenario de Seguridad

El sistema deberá impedir, en la medida de todo lo posible , los fallos de seguridad como intrusos que puedan acceder a la pagina web haciéndose pasar por usuarios con determinados permisos dentro de esta, o el acceso a los datos, pudiendo modificarlos, borrarlos o extraerlos.

1. Fuente: Acceso a la información privada o intrusión.
2. Estímulo: Restringir acceso a datos.
3. Entorno: Explotación.
4. Artefacto: Pagina web, servidor y base de datos.
5. Respuesta: Acceso mediante claves seguras.
6. Medida de la Respuesta: numero de intrusiones y acceso a datos de forma ilícita:0.
7. Atributo de calidad afectado: ATR005.

Escenario de Confiabilidad

La pagina web deberá proteger que los equipos de los usuarios queden infectados con virus al acceder a la pagina web, protegiéndolos de cross site scripting o que los datos descargables contengan algún tipo de software malicioso.

1. Fuente: Equipos de los usuarios.
2. Estímulo: Acceso a la pagina o descarga de datos.
3. Entorno: Explotación.
4. Artefacto: Pagina web.
5. Respuesta: Aumento de la seguridad de la pagina web.
6. Medida de la Respuesta: numero de reportes sobre malware:0.
7. Atributo de calidad afectado: ATR006.