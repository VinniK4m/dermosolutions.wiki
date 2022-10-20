### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|dermosolutions|https://github.com/VinniK4m/dermosolutions  |Almacenar la documentación y el código de la aplicación dermosolutions   |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|main    | Rama con el código fuente de las funcionalidades entregadas al cliente   |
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
|	Commit en feature/CF01   |	XXX	|	Actualizar la rama feature/CF01    que corresponde al desarrollo de la historia de usuario CF01, se marcará con commit feature/CF01: XXXX; en caso de que las pruebas unitarias locales sean ok colocar (Verde) y en caso de falla (Rojo)	| repositorio  feature/CF01   |
|	merge release/0.1| Pipeline |	Se construye el pipeline que realiza el merge desde develop, ejecutando test y crea release | repositorio release/0.1 |
|	Merge main| Pipeline	|	Con el uso del Pipeline de release se realiza el merge desde la rama release a main | main |
|	Conflictos features| Desarrolladores|	En caso de conflictos al realizar commit y merge (pipeline), se resuelve local y se realiza un nuevo commit CONFLICTO merge | feature/* |
|	Resolver bug| Desarrolladores|		Realizar checkout a nueva branch basado en develop para resolver bugs| bugfix/* |
|	Resolver bug en main | Desarrolladores|		Realizar checkout a nueva branch basado en main para resolver bugs| hotfix/* |
