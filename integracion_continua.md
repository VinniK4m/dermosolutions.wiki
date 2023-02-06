#### Backend. 

La integración continua se hará con base a Github Actions, el cual se puede aprecia el script en el siguiente enlace, y el funcionamiento de este en su primera ejecución. [https://github.com/VinniK4m/dermosbkend/blob/master/.github/workflows/django.yml](https://github.com/VinniK4m/dermosbkend/blob/master/.github/workflows/django.yml)
El resultado de su ejecución se visualiza en la siguiente imagen: ![image](https://user-images.githubusercontent.com/78054065/215363281-86399f87-fc81-4c6b-ada8-5ecfbe00070c.png)


El despliegue continuo inicial del backend se realizo en la plataforma Render [https://dashboard.render.com](https://dashboard.render.com) 
|Aplicaciones contenidas| Imagen del deploy|
|-|-|
|![rerenderdespliegue](https://user-images.githubusercontent.com/78054065/215298771-950fc63b-8943-44bc-ad14-c357a6e17cee.jpg)|![deploy_render](https://user-images.githubusercontent.com/78054065/215298902-6bd9f446-d21a-453d-a120-e49c6a59f050.jpg)|

#### App Movil
La integración continua se hará con base a Github Actions, el cual se puede aprecia el script en el siguiente enlace, y el funcionamiento de este en su primera ejecución.
[Script Github Action Pipeline](https://github.com/albcm-uniandes/dermosolution-app/blob/main/.github/workflows/main.yml)

![image](https://user-images.githubusercontent.com/78766013/215361138-5feb05a6-ad68-4213-bc66-eed68294ffee.png)

En este podemos apreciar los pasos para cada job, en este caso, instalamos flutter, dependencias, corremos los archivos de internacionalización, construimos el apk, corremos pruebas unitarias, generamos el reporte de cobertura, subimos el reporte a nuestra plataforma de revisión de cobertura llamada CodeCov [enlace codecov](https://app.codecov.io/gh/albcm-uniandes/dermosolution-app).

Actualmente no tenemos despliegue continuo para la aplicación movil, debido a las limitaciones para crear organización en el android marketplace. Por tanto el entorno de ejecución de esta es emulación y ejecución en dispositivo fisico en local.

#### FrontEnd Web

La integración continua se hará con base a Github Actions, el cual se puede aprecia el script en el siguiente enlace, y el funcionamiento de este.

[Script Github Actions](https://github.com/cesar-chembi/dermosolution-web/blob/master/.github/workflows/angularci.yml)

![ci-web](https://user-images.githubusercontent.com/78027763/215393150-736f2f39-b0b1-4cec-9b19-e471777d39d7.png)

La ejecución del flujo de trabajo se hace siguiente los siguientes pasos

* Instalación de node.js
* Instalación de dependencias
* Creación del build
* Ejecución de pruebas

##### CI FrontEnd Web

* Semana 01 - Proyecto 02

Actualmente no se tiene despliegue continuo para la aplicación web, ocasionado por problemas de configuración de los servicios de AWS. Actualmente se esta trabajando para realizar las correcciones necesarias.

* Semana 02 - Proyecto 02

Por problemas con la configuración sobre AWS se busco una alternativa para la etapa de desarrollo mientras se plantea una solución para la fase de producción. Actualmente se esta desplegando la aplicación en [render.com](render.com) usando la rama master en la dirección https://dermoweb.onrender.com/. A continuación se prensetan las evidencias de configuración y despliegue

**Configuración**

![CI01](https://user-images.githubusercontent.com/78027763/216902657-5b20d0a9-808b-4b03-bbfd-f0dcc2c536a0.png)

**Build**

![CI02](https://user-images.githubusercontent.com/78027763/216902663-7dd9da9e-9269-4545-a786-53fbaa8129c0.png)

![CI03](https://user-images.githubusercontent.com/78027763/216902665-fc454ea2-74c6-4bc3-b884-1b1261813fdc.png)

**Desliegue**

![CI04](https://user-images.githubusercontent.com/78027763/216903014-3272eee2-e0df-4177-b028-2c8f4b129ad1.png)

