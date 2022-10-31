##  **Definición de frameworks y ambientes**

### Framework para pruebas
En este apartado se definen las herramientas, framework, librerias y servicios a usar en el proyecto de dermosolutions, con el fin de llevar a cabo la estrategia de pruebas

#### Framework componente web: Backend

* Pytest para las pruebas unitarias del API
* Faker, libreria para la generación aleatoria de datos
* Libreria de testing POSTMAN

#### Framework componente web: FrontEnd

* Recorder Google Chrome o Selenium para pruebas de integración
* Faker, libreria para la generación aleatoria de datos
* Jasmine, para pruebas de integración y unitarias

#### Framework componente movil

* Para el desarrollo de las pruebas se hará uso de Firebase test Lab, el cual es un servicio de pruebas de
aplicaciones que permite mejorar la calidad de las aplicaciones web y móviles, a través de ensayos en un amplio
rango de navegadores de escritorio y dispositivos móviles reales, sin tener que aprovisionar y administrar
ninguna infraestructura de pruebas. El servicio permite ejecutar las pruebas de forma concurrente para agilizar la ejecución de su suite. Además,
genera videos y registros que ayudarán a identificar rápidamente los problemas con la aplicación.
Test Lab usa dispositivos de producción reales que se ejecutan en un centro de datos de Google para probar
tu app. En estos dispositivos, se escriben API actualizadas en la memoria flash y la configuración regional es
personalizable. Esto permite que hagas pruebas de uso de la app en el hardware y las configuraciones que
enfrentará en el uso real.

* Paquete test y flutter_test para las pruebas unitarias y utilidades para probar widgets

### Ambientes 
#### Ambientes integrados de desarrollo 
Un ambiente de desarrollo es todo aquello que se necesita a la hora de desarrollar una app o un software. El objetivo principal es maximizar el rendimiento del desarrollo, ofreciendo servicios integrales en un solo programa.

Para el desarrollo del proyecto se han definido los siguientes ambientes

* Pycharm y Visual Studio Code como IDE para el backend, frontend y  movil
* Flutter como SDK para el desarrollo de la app en Android 

#### Ambiente cloud para backend
* GCP como conjunto de herramientas y servicios de cloud computing
* Se utilizarán dos ambientes para el despliegue, desarrollo y producción.


