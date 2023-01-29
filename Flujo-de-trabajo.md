### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|Dermosolutions Backend|https://github.com/VinniK4m/dermosbkend  | Repositorio con backend   |
|Dermosolutions Web|https://github.com/cesar-chembi/dermosolution-web  |Repositorio con frontend web   |
|Dermosolutions App|https://github.com/albcm-uniandes/dermosolution-app  | Repositorio con App   |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|master    | Rama con el código fuente de las funcionalidades entregadas al cliente   |
|release/0.1  | Esta rama contiene la versión estable del Sprint 1.   |
|develop  | Rama donde se integran los cambios realizados en cada feature por los desarrolladores del equipo. |
|feature/* | Rama feature que contiene la implementación de la historia de usuario |
|bugfix/*| Rama que contiene la correccion de un bug en la rama develop |
|hotfix/*   | Rama que contiene la implementación de la solución de un bug en producción |


### Flujo
---

![gitflow-workflow](https://user-images.githubusercontent.com/78054065/130893091-95ea4371-c9ce-45f1-a33a-6bbb43fb1058.jpg)


  
### Acuerdos
---
  
|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|	Crear rama en feature   |	Desarrolladores	|	Se nombrara con el código de la historia de usuario asignada ejemplo: **HUXX**   |
|	Commit en feature/HUXX   |	Desarrolladores	|	Actualizar la rama feature/HUXX    que corresponde al desarrollo de la historia de usuario HUXX, se marcará con commit "HU01: Mensaje del cambio" 	| repositorio  feature/HUXX   |
|	Pull Request | Desarrolladores| Al finalizar un commit se debe crear un pull-request de mezcla con develop y asignar como revisores al resto del equipo de desarrolladores| develop |
|	merge release/0.1| Pipeline |	Se construye el pipeline que realiza el merge desde develop, ejecutando test y crea release | repositorio release/0.1 |
|	Merge main| Pipeline	|	Con el uso del Pipeline de release se realiza el merge desde la rama release a main | main |
|	Conflictos features| Desarrolladores|	En caso de conflictos al realizar commit y merge (pipeline), se resuelve local y se realiza un nuevo commit CONFLICTO merge | feature/* |
|	Resolver bug| Desarrolladores|		Realizar checkout a nueva branch basado en develop para resolver bugs| bugfix/* |
|	Resolver bug en main | Desarrolladores|		Realizar checkout a nueva branch basado en main para resolver bugs| hotfix/* |

