## Configuración del ambiente de trabajo DevOps

### Parametrización de integración continua / despliegue continuo


| Tipo | Repositorio | Lenguaje |
|------|------|-----|
|Backend| [https://github.com/VinniK4m/dermosbkend](https://github.com/VinniK4m/dermosbkend) | Python |
|Web | [https://github.com/cesar-chembi/dermosolution-web](https://github.com/cesar-chembi/dermosolution-web) | Typescript |
|App |[https://github.com/albcm-uniandes/dermosolution-app](https://github.com/albcm-uniandes/dermosolution-app) | Dart - Flutter |

En la siguiente página se detalla la información de Integración continua. [Click aquí](integracion_continua)

### Sprint Backlog y asignación por integrante

Como herramienta de seguimiento del backlog se usa Jira en el siguiente enlace [Backlog Jira](https://dermoapp-g3.atlassian.net/jira/software/projects/DGP/boards/2/backlog)



| Identificador          | Nombre       |  Responsable | 
|------------------------|--------------|--------------|
| [HU02](HU02) | Registrar soportes de autenticidad | Giovanny Briceño |  
| [HU05](HU05) | Reclamar o liberar un caso |  Cesar Chembi | 
| [HU08](HU08) | Consultar la lista de diagnósticos que un médico ha realizado |  Cesar Chembi | 
| [HU10](HU10) | Aceptación de términos|  Albeiro Cuadrado | 
| [HU12](HU12) | Diligenciar perfil dermatologico |  Juan Acevedo |
| [HU14](HU14) | Crear solicitud de diagnostico |  Albeiro Cuadrado |
| [HU15](HU15) | Configuración DermoSolutions |  Juan Acevedo |
| [HU17](HU17) | Ver detalles del caso |  Juan Acevedo |
| [HU22](HU22) | Listar casos de paciente |  Albeiro Cuadrado |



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
Se avanza con la estrategia de pruebas unitarias para cada proyecto de manera progresiva. Adicionalmente usareos el servicio de CodeCov para la visibilidad y monitoreo de la cobertura de código, Al mismo tiempo que SonarCloud para la detección de incidencias de calidad como code smells, duplicaciones, incidencias de seguridad etc.


#### App movil
![image](https://user-images.githubusercontent.com/78766013/215394359-c6dab35a-03fc-43bd-bc7e-e0879f99e73f.png)

#### Backend
![testUBackEnd](https://user-images.githubusercontent.com/78054065/215401911-2f22d200-8f2b-4d54-95a9-8738a663aacd.png)
![testUBackEndGH](https://user-images.githubusercontent.com/78054065/215401907-0079a9b4-dc10-4a8b-a591-4bdf9d271aa8.png)

#### Web
![prueba-web](https://user-images.githubusercontent.com/78027763/215394894-21fd2f44-184f-422a-b300-5282f4e0411e.png)


## Evidencias de avance semana 3

[Gráficas del proyecto semana a semana](graficas)

[Revisión de código - SonarQube](revision)



## Tablero del Proyecto

Para la gestión del proyecto se continua usando jira. En el siguiente enlace se presenta este [tablero](https://dermoapp-g3.atlassian.net/jira/software/projects/DGP/boards/2)

## Video con evidencias
