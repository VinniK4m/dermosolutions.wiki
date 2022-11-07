# 0. Versión del documento

|Versión|Descripción|
|:----|:----|
|003|Se añaden las observaciones de estrategia de pruebas para los atributos observabilidad y usabilidad dentro de las secciones 2.4 TNT y 2.5 Distribución de esfuerzos |

# 1. Aplicación bajo pruebas

## 1.1 Nombre aplicación 
Dermosolutions

## 1.2 Version
V1.0.0

## 1.3 Descripción
Dermosolutions es un conjunto de aplicaciones orientadas a la telemedicina que buscan facilitar la interacción entre usuarios que desean conocer información fiable de diagnósticos y tratamiento de incidencias dermatológicas de manera supervisada por un profesional de la salud y también por medio del diagnóstico automatizado.

## 1.4 Funcionalidades CORE:
|Prioridad|Historia|PHU|Seleccionadas|
|:----|:----|:----|:----|
|1|HA02 - Diligenciar perfil de usuario|5|5|
|2|HA03 - Diligenciar perfil dermatologico|5|5|
|3|HW01 - Registrarme como médico|5|5|
|4|HW02 - Registrar soportes de autenticidad|3|3|
|5|HA04 - Crear caso|5|5|
|6|HA08 - Anexar imágenes al caso|3|3|
|7|HA05 - Crear solicitud de diagnostico|5|5|
|8|HW03 - Visualizar el listados de casos disponibles|3|3|
|9|HW05 - Reclamar o liberar un caso|1|1|
|10|HW06 - Registrar el diagnóstico un caso|5|5|
|11|HA12 - Aprobar o rechazar un diagnostico|1|1|
|12|HA07 - Tratamiento automático|5|5|
|13|HW04 - Visualizar información de un caso clínicos|3|3|
|14|HA10 - Dudas seguimiento tratamiento|3|3|
|15|HA11 - Imágenes seguimiento tratamiento|3|3|
|16|HW13 - Realizar seguimiento|3|3|
|17|HW07 - Consultar la lista de casos que un médico ha diagnosticado|3|3|
|18|HW09 - Consultar la lista de diagnósticos que un médico ha realizado|3|3|
|19|HA06 - Configuración DermoSolutions|1|1|
|20|HA01 - Aceptación de terminos|1|1|
| | |66|66|


## 1.5 Diagrama de arquitectura:

![image](https://user-images.githubusercontent.com/78766013/198925039-cb2f3ebd-ee51-43e8-a240-490c854c481d.png)

La arquitectura general de Dermosolutions puede ser fácilmente explicada con el diagrama de componentes
que se encuentra en la Figura 1, desacoplada y basada en una arquitectura orientada a servicios,
acompañada de los siguientes componentes que se describen a continuación:

**• Aplicación móvil**
- Este sistema es el encargado de la operación de la solución desde el punto de vista del actor
paciente
- Consumo el servicio de Backend API para realizar procesos relacionados con la creación y
gestión de los casos dermatológicos, subir muestras y gestionar los tratamientos.
- Debe contar con atributos como el caching para persistir la información en caso de perder la
conexión.
- Inicialmente estos componentes serán lanzados en la versión movil de android más reciente

**• Backend API:**
- Esta capa permite persistir y exponer las configuraciones y servicios que usan los demás
servicios.
- DermoSolution usara un ORM aún por definir diseñado para trabajar con diferentes motores de
bases de datos como PostgreSQL, MySQL, SQLite3 etc.
- Su protocolo de interoperabilidad será basado en el intercambio de HTTP requests teniendo
como referencia el protocolo REST
- Este componente será el encargado de llevar a cabo las integraciones necesarias a los
repositorios de ontologías para los diagnósticos automatizados.

**• Front End Web.**
- Será en el componente encargado de la interfaz de operación desde el punto de vista del actor
medico
- Consumirá el servicio de Backend API para realizar procesos relacionados a la asignación de
casos, reportes de historias médicas, realización de diagnósticos, gestión de citas, entre otras
- Sera construida con la ayuda de frameworks javascript por lo fácil que favorecen atributos como
la mantenibilidad y la velocidad de implementación
- Esta aplicación estará soportada por el top 10 de navegadores más populares.
Plantilla elaborada por

**• Integración a repositorios de ontologías.**
- Este componente se aloja dentro del Backend API y será el encargado de integrarse con un
conjunto diverso de repositorios de información y APIs que permitan facilitar el proceso de
diagnóstico automático de patologías y lesiones dermatológicas.
- El módulo debe poseer alta modificabilidad, ya que, dentro de las restricciones de negocio, se
menciona la facilidad de extensión con ligeros cambios en la configuración más no en la
implementación. 

## 1.6 Diagrama de contexto:
Los roles de los usuarios en Dermosolutions se clasifican en Médico y paciente. En la figura 2 se muestra el
diagrama de contexto de la aplicación. Se puede observar como a través de la plataforma se interactúa con
las soluciones como caja negra el cual se encuentra conformado por ( BackendAPI, FrontEnd y AppMovil ) y
el sistema externo encargado de los diagnósticos automatizados basados en repositorios de información o
servicios de tercero.

![image](https://user-images.githubusercontent.com/78766013/198925433-49952241-fd7a-4a89-aa6a-961f49c08f5e.png)


## 1.7 Modelo de datos
![image](https://user-images.githubusercontent.com/78766013/198925454-d2392792-7dd0-48e6-a35d-0d051ad29966.png)


## 1.8 Modelo de GUI
El modelo será ilustrado de manera descriptiva debido a la etapa del proyecto en el que aún no han sido
elaborado los mock ups a continuación

**Interfaz Móvil**

**Vista principal**

Vista que incluye acceso rápido al perfil del paciente y el listado de casos activos.

**Vista perfil**

En esta vista se podrá visualizar la información personal del paciente en conjunto con la opción de editar los
campos y realizar la iniciación de configuración del perfil dermatológico

**Vista de detalle de caso**

Se muestra la vista detalle de cada caso que incluye información básica del médico, seguimiento del caso,
estado de la solicitud, información básica del tratamiento y la opción de aceptar o rechazar un diagnóstico.

**Vista creación de caso**

En esta vista se busca de manera usable definir la parte del cuerpo en donde se encuentra la lesión o patología,
en esta vista se permitirá añadir los soportes médicos correspondientes al caso y se dará la opción de elegir
entre diagnostico automático o diagnostico personalizado

**Vista detalle de tratamiento**

En esta vista podremos ver los detalles asociados al tratamiento el cual incluye la información de los
medicamentos, posología, frecuencia y poder establecer recordatorios

**Interfaz Web**

**Vista principal**

Vista principal de la aplicación el cual brinda acceso rapido al perfil del medico y al listado de casos activos
asociados a la especialidad definida en el perfil

**Vista de detalle de caso**

Se muestra la vista detalle de cada caso que incluye información básica del paciente, seguimiento del caso,
estado de la solicitud, información básica del tratamiento y la opción de aceptar o rechazar el caso. Desde esta
vista también se brinda la opción de incluir un tratamiento relacionado, programar cita, dar seguimiento al caso
por medio de mensajes y visualizar las evidencias fotográficas.

**Vista de reportes**

En esta vista podremos configurar la herramienta para la generación de reportes en el cual el medico este
interesado

**Vista de perfil**

En esta vista se podrá observar la información personal del médico, al mismo tiempo se dispone la edición de
la información de este y la inclusión de los soportes qu

# 2. Contexto de la estrategia de pruebas
## 2.1 Objetivos
### 2.1.1 Objetivo General
Desarrollar e implementar una estrategia de pruebas para determinar si el software DermoSolutions, cumple
con los criterios de calidad establecidos por el equipo de desarrollo y el cliente.

### 2.1.2 Objetivos Especificos
- Desarrollar y ejecutar un conjunto de pruebas exploratorias para conocer el funcionamiento del software
- Usar una estrategia de pruebas de integración y/o end-to-end que permite verificar como interactúan los
diferentes módulos de la aplicación a partir de la información previamente recolectada
- Aplicar pruebas de carga para determinar el límite de los módulos que permiten la normal operación del
software
- Desarrolla e implementar pruebas unitarias de las diversas aplicaciones que conforman DermoSolution


## 2.2 Duración de la iteración de pruebas
Basado en el personal y las horas disponible para la ejecución de las pruebas, se muestra en la tabla 1 como
será el plan de trabajo.

![image](https://user-images.githubusercontent.com/78766013/198925895-5bdb6bb1-02e7-4b22-8c22-8b1c96d64e83.png)

Se tiene un estimado que, para el cumplimiento de las pruebas, cada ingeniero se tome 15% de las horas
totales de inversión para la ejecución del plan de prueba es por ello que para una semana de 48 horas cada
ingeniero invertirá por semana 7 horas aproximadamente.

## 2.3 Presupuesto de pruebas
- Cuatro ingenieros de softwares capacitados en la ejecución de estrategia y tácticas de pruebas
con una dedicación total de 7h semanales
- 200 USD en Créditos de la nube GCP

### 2.3.1 Recursos humanos
El perfil de “Ingeniero de software” para la realización de las pruebas, deberá cumplir con el perfil que se
describe a continuación:
Profesional con estudios en ingeniería de automatización, sistemas, electrónica, telecomunicaciones, software,
mecatrónica o carreras afines con conocimientos en automatización de pruebas, manejo de pruebas funcionales
y no funcionales, servicios en la nube, bases de datos y programación web / movil.
Experiencia en Javascript, Nodejs, Android, Kotlin, Flutter, GCP, bases datos relacionales y herramientas para
reporte de incidencias. Preferiblemente con certificación.
El tiempo estipulado para el periodo de prueba es de 12 horas semanales por cada ingeniero, distribuidas en
jornadas laborales de lunes a domingo de manera remota y horario autónomo.

### 2.3.2 Recursos computacionales
Los equipos para la realización de las pruebas estarán clasificados en dos categorías; la primera cuenta con
los equipos de cómputos básicos que permiten la gestión de las pruebas y la segunda incluye los dispositivos
donde deberán ser ejecutadas estas. Para este caso se hará uso del servicio Google Firebase Test Lab con el
fin de testear la aplicación MOVIL de DermoSolutions en múltiples dispositivos

#### 2.3.2.1 Equipos de gestión y comunicación
Para la gestión de las pruebas se usarán equipos de cómputo que tengan por lo menos las siguientes
características:
- Procesador Core I3 o equivalentes
- Disco de estado sólido con una capacidad de 240 gigas o superior
- Capacidad en memoria RAM de 4 gigas o superior
- Sistema operativo Windows 10 Pro o distribuciones Linux con Kernel 5 en adelante
- Conexión a Internet a través de conexión GigaEthernet
Para el tráfico de datos se deberá contar con una conexión a Internet estable, por medio de canales cableados
y con un ancho de banda mínimo de 50 megas por equipo de cómputo usado.

#### 2.3.2.2 Firebase Test Lab 
Para el desarrollo de las pruebas se hará uso de Firebase test Lab, el cual es un servicio de pruebas de
aplicaciones que permite mejorar la calidad de las aplicaciones web y móviles, a través de ensayos en un amplio
rango de navegadores de escritorio y dispositivos móviles reales, sin tener que aprovisionar y administrar
ninguna infraestructura de pruebas.

El servicio permite ejecutar las pruebas de forma concurrente para agilizar la ejecución de su suite. Además,
genera videos y registros que ayudarán a identificar rápidamente los problemas con la aplicación.

Test Lab usa dispositivos de producción reales que se ejecutan en un centro de datos de Google para probar
tu app. En estos dispositivos, se escriben API actualizadas en la memoria flash y la configuración regional es
personalizable. Esto permite que hagas pruebas de uso de la app en el hardware y las configuraciones que
enfrentará en el uso real.


### 2.3.3  Recursos Económicos para la contratación de servicios/personal:
La distribución de los recursos económicos se hará de acuerdo con la prueba hacer ejecutada. En la tabla 2,
se muestra el plan de tareas con las horas asignadas.

**Firebase Test lab:**

Presupuesto tomado: $ 200 USD

![image](https://user-images.githubusercontent.com/78766013/198926108-f65c5632-8f95-44b2-8084-6176601492d9.png)

Para la ejecución de las pruebas exploratorias se hará uso de los equipos de cómputo entregados a cada
ingeniero, en los cuales deberán tener instaladas todas las herramientas necesarias para realizar la etapa inicial
del proyecto.

**SonarLint (https://www.sonarlint.org/)**

Presupuesto tomado: $ 0 USD

Se usará la extensión de IDE SonarLint, como analizador estático de código con el fin de detectar y corregir
error de calidad. Esta extensión no tiene ningún costo.


# 2.4 TNT ( Tecnicas, Niveles y tipos ) de pruebas:
Para el cumplimiento de los objetivos se hace necesario aplicar diferentes tipos y técnicas de pruebas en los
niveles asociados a la aplicación.

Para el cumplimiento del objetivo 1 y 4 “Desarrollar y ejecutar un conjunto de pruebas exploratorias para conocer
el funcionamiento del software”, se deberán aplicar a nivel de unidad y sistema, diferentes tipos y técnicas que
permitan al equipo de calidad conocer cómo funciona de forma granular y como un todo el sistema. Un tipo de
prueba usado será la de caja negra y blanca, para mirar la respuesta ante diferentes tipos de entradas.

En el objetivo 2 “Usar una estrategia de pruebas de integración que permite verificar como interactúan los
diferentes módulos de la aplicación a partir de la información previamente recolectada”, se busca identificar
como los diferentes módulos, funciones y pequeñas partes del sistema hacen un todo; es por eso, por lo que
se hace necesario evaluar a nivel de integración y sistema, el relacionamiento entre ellos. Algunos de los tipos
y técnicas utilizadas en lograr este objetivo, involucran el envió de datos bien y mal formados entre módulos, al
igual que el uso de APIs de automatización que permitan identificar problemas de relacionamiento.

Para los niveles de sistema y aceptación, se aplicarán tipos y técnicas que permitan verificar que el aplicativo
es capaz de responder de la forma adecuada ante múltiples usuarios, que van a realizar las tareas normales
para las que fue pensado el programa; pero de igual forma a un manejo por fuera de lo habitual. Se aplicarán
técnicas que permitan ver el software como un todo, como es el caso de la exploración sistemática y las pruebas
aleatorias. Los anteriores elementos buscan dar cumplimiento al objetivo 3 “Aplicar pruebas de carga para
determinar el límite de usuarios posibles que permite el software”.

Las técnicas, niveles y tipos de las pruebas aplicadas al proyecto se muestran en la tabla 3.

Tabla 3. TNT

![image](https://user-images.githubusercontent.com/78766013/198926199-dc27f8a9-e3c6-4495-852f-924f4a47bbc9.png)


Finalmente, Para cumplir los objetivos " Aplicar pruebas de internacionalización en la aplicación Web y movil ", se utilizará el servicio de cambio de localización que ofrece la herramienta FirebaseTestLab, el cual permite evaluar la internacionalización. 
Al ultimo objetivos "Aplicar pruebas de usabilidad", utilizarermos [Axe](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd) para validar atributos de accesibilidad, sin embargo para las pruebas de usabilidad, se utizarán pruebas de guerrilla previa al lanzamiento de la aplicacion, la idea a futuro es utilizar servicios de usabilidad remoto que midan las interacciones del usuario posterior al lanzamiento


# 2.5 Distribución de esfuerzo
A partir de la información en la Tabla 1. Plan de trabajo y la Tabla 2. Distribución de horas en Firebase Test lab;
se puede aplicar el patrón de distribución de esfuerzo de pirámide de automatización, en el cual, se le da nivel
de esfuerzo medio para la implementación de pruebas manuales. Este tiempo equivale a 14 horas en total de
cada uno de los ingenieros, las cuales se dedicarán a la etapa de exploración.

El porcentaje de las horas restantes serán usadas en pruebas automatizadas, tiempo en el cual el grupo de
ingenieros se encargan de las etapas de verificación de las condiciones de integración y de carga de la
aplicación. El total de horas usadas en estas pruebas será de 28 horas por ingeniero a lo largo del proyecto.

Es de aclarar que se está dejando un tiempo de dos horas por ingeniero, como tiempo de reposición frente a
los posibles retrasos en el cumplimiento del proyecto.

Las pruebas E2E entraran dentro del contexto de las pruebas automatizadas, adicionalmente para las pruebas
de carga se necesitará 7 horas por ingeniero en total.

La última semana será usada para el análisis de resultados y generación de informes.

**Componentes a probar**
Los componentes a probar estarán relacionados de la siguiente manera:

1. Para aplicaciones orientadas al cliente como la Aplicación Web y Aplicación móvil, irá concentrada la
implementación de pruebas de integración, end-to-end y exploración. Debido a que serán los
componentes con el que el usuario intervendrá, así necesitaremos que la interfaz sea usable y
agradable

2. Para aplicaciones del lado del servidor como el Web backend API y la integración con los repositorios
de ontología, se usarán más pruebas de tipo unitaria, en donde se garantice a nivel de caja blanca la
calidad del código escrito, su funcionalidad y la mantenibilidad con el uso de linters

3. Las pruebas de sistema estarán enfocadas en la integración ya que es una de las prioridades el
diagnostico automático. 

Los componentes que contienen interfaz como la aplicación web y la aplicación movil se harán pruebas de internacionalización validando los atributos o etiquetas usados, aplicando estrategias de localización. Finalmente la usabilidad se hará en la ultima semana de la estrategía prueba de guerrilla, para validar con usuarios de prueba la experiencia de usar la aplicación, sin embargo, se espera que de manera remota se pueda medir la usabilidad y la interacción del usuario. 
