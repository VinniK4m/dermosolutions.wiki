## Configuración del ambiente de trabajo DevOps

### Parametrización de integración continua / despliegue continuo
[Detalles de Integración continua](integracion_continua)

| Tipo | Repositorio | Lenguaje |
|------|------|-----|
|Backend| [https://github.com/VinniK4m/dermosbkend](https://github.com/VinniK4m/dermosbkend) | Python |
|Web | [https://github.com/cesar-chembi/dermosolution-web](https://github.com/cesar-chembi/dermosolution-web) | Typescript |
|App |[https://github.com/albcm-uniandes/dermosolution-app](https://github.com/albcm-uniandes/dermosolution-app) | Dart - Flutter |

#### Backend. 
El despliegue continuo inicial del backend se realizo en la plataforma Render [https://dashboard.render.com](https://dashboard.render.com) 
|Aplicaciones contenidas| Imagen del deploy|
|-|-|
|![rerenderdespliegue](https://user-images.githubusercontent.com/78054065/215298771-950fc63b-8943-44bc-ad14-c357a6e17cee.jpg)|![deploy_render](https://user-images.githubusercontent.com/78054065/215298902-6bd9f446-d21a-453d-a120-e49c6a59f050.jpg)|

#### App Movil
La integración continua se hará con base a Github Actions, el cual se puede aprecia el script en el siguiente enlace, y el funcionamiento de este en su primera ejecución.
[Script Github Action Pipeline](https://github.com/albcm-uniandes/dermosolution-app/blob/main/.github/workflows/main.yml)

![image](https://user-images.githubusercontent.com/78766013/215361138-5feb05a6-ad68-4213-bc66-eed68294ffee.png)

En este podemos apreciar los pasos para cada job, en este caso, instalamos flutter, dependencias, corremos los archivos de internacionalización, construimos el apk, corremos pruebas unitarias, generamos el reporte de cobertura, subimos el reporte a nuestra plataforma de revisión de cobertura llamada CodeCov [enlace codecov](https://app.codecov.io/gh/albcm-uniandes/dermosolution-app) 

### Sprint Backlog y asignación por integrante

Como herramienta de seguimiento del backlog se usa Jira en el siguiente enlace [Backlog Jira](https://dermoapp-g3.atlassian.net/jira/software/projects/DGP/boards/2/backlog)


| Identificador Historias de usuario Spint1         | Nombre       | Responsable | 
|------------------------|--------------|-------------|
| [HU01](HU01) | Registrarme como médico  | Giovanni Briceño |  
| [HU06](HU06) | Registrar el diagnóstico un caso |  Cesar Chembi | 
| [HU07](HU07) | Consultar la lista de casos que un médico ha diagnosticado | Cesar Chembi | 
| [HU11](HU11) | Diligenciar perfil de usuario|  Juan Acevedo | 
| [HU13](HU13) | Crear caso |  Albeiro Cuadrado |

### Commits / pullrequest

| Tipo | Repositorio | Link de pull Request|
|------|------|-----|
|Backend| [https://github.com/VinniK4m/dermosbkend](https://github.com/VinniK4m/dermosbkend) |[https://github.com/VinniK4m/dermosbkend/pulls](https://github.com/VinniK4m/dermosbkend/pulls)|
|Web | [https://github.com/cesar-chembi/dermosolution-web](https://github.com/cesar-chembi/dermosolution-web) |[https://github.com/cesar-chembi/dermosolution-web/pulls](https://github.com/cesar-chembi/dermosolution-web/pulls)|
|App |[https://github.com/albcm-uniandes/dermosolution-app](https://github.com/albcm-uniandes/dermosolution-app) |[https://github.com/albcm-uniandes/dermosolution-app/pulls](https://github.com/albcm-uniandes/dermosolution-app/pulls) |

### Flujo de trabajo y estrategia de versionamiento 

- Para la estrategía de versionamiento usaremos Git como sistema de control de versiones.
- El nombramiento de versiones se hará de tipo semántico de la forma X.Y.Z. Donde X representa versiones mayores de tu app, Y indica las actualizaciones a alguna versión y Z corresponde a corrección de errores. Para todas las aplicaciones
- El flujo de trabajo esta definido en el siguiente enlace [Flujo de trabajo](https://github.com/VinniK4m/dermosolutions/wiki/Flujo-de-trabajo) y este aplica para los tres repositorios

### Ejecución de pruebas

## Evidencias de avance semanal

[Gráficas del proyecto semana a semana](graficas)

[Revisión de código - SonarQube](revision)



## Tablero del Proyecto

Para la gestión del proyecto se continua usando jira. En el siguiente enlace se presenta este [tablero](https://dermoapp-g3.atlassian.net/jira/software/projects/DGP/boards/2)

## Video con evidencias


