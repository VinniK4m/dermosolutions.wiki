##  **DEFINICIÓN DE FRAMEWORKS Y AMBIENTES**

### **Recursos Computacionales**

Los equipos para la realización de las pruebas estarán clasificados en dos categorías; la primera cuenta con los equipos de cómputos básicos que permiten la gestión de las pruebas y la segunda incluye los dispositivos donde deberán ser ejecutadas estas. 

Para este caso se hará uso del servicio Google Firebase Test Lab con el fin de testear la aplicación MOVIL de DermoSolutions en múltiples dispositivos.

#### Equipos de gestión y comunicación


Para la gestión de las pruebas se usarán equipos de cómputo que tengan por lo menos las siguientes
características:

* Procesador Core I3 o equivalentes
* Disco de estado sólido con una capacidad de 240 gigas o superior
* Capacidad en memoria RAM de 4 gigas o superior
* Sistema operativo Windows 10 Pro o distribuciones Linux con Kernel 5 en adelante
* Conexión a Internet a través de conexión GigaEthernet

Para el tráfico de datos se deberá contar con una conexión a Internet estable, por medio de canales cableados
y con un ancho de banda mínimo de 50 megas por equipo de cómputo usado.

##### Firebase Test Lab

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

### **Frameworks**

Un framework se puede definir como un entorno de trabajo que facilita la labor de programación, ofreciendo características y funciones que aceleran el proceso, reduciendo los errores, favoreciendo el trabajo colaborativo y para obtener un producto de mayor calidad.

Para el desarrollo del proyecto se han definido los siguientes frameworks

* Flask para el desarrollo del API
* Pytest para las pruebas unitarias del API
* Angular para la aplicación web

### **Ambientes**

Un ambiente de desarrollo es todo aquello que se necesita a la hora de desarrollar una app o un software. El objetivo principal es maximizar el rendimiento del desarrollo, ofreciendo servicios integrales en un solo programa.

Para el desarrollo del proyecto se han definido los siguientes ambientes

* Pycharm y Visual Studio Code como IDE para el backend y el frontend
* Flutter como SDK para el desarrollo de la app en Android 
* AWS como conjunto de herramientas y servicios de cloud computing