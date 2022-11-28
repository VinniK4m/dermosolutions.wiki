# EJECUCIÓN DE EXPERIMENTOS

## Experimento Interoperabilidad
|Presentación |Fuentes |Video Apoyo |
|--|--|--|
|[Ver documento](https://github.com/VinniK4m/dermosolutions/files/10099709/resultadoExperimento1-4bidden.pdf) | Zip - [descargar](https://user-images.githubusercontent.com/78054065/204247211-084e74df-944c-4bce-9e69-ccc799cec520.png) |Video de pruebas experimento 01. [Video](https://user-images.githubusercontent.com/78027763/204117512-3c605234-2a20-4e4e-bba5-84a4cfe4516a.mp4)|



klsjdfljks




## Experimento Usabilidad:  

### Información general
#### Proposito
Comprobar y verificar el uso de módulos en Flutter para mejorar la operabilidad del usuario, permitiendo
que la identificación de patologías y enfermedades se haga de una forma simple y sin ambigüedades
para el paciente. (Identificación de zonas del cuerpo a través de imágenes). Para ello la propuesta es
validar la táctica de usabilidad llamada "Aggregate " el cual permite agrupar objetos de nivel inferior
como son las partes del cuerpo en un solo grupo, de modo que las operaciones se puedan aplicar tanto
al grupo como a sus elementos. Esto liberará al usuario de la carga de escribir la parte del cuerpo
afectada, hacer la misma operación repetidamente, evitar nombres coloquiales, problemas del lenguaje
y errores de escritura.

#### Resultados obtenidos
* Se logró  que con el experimento se pueda identificar una zona del cuerpo el 100% de las veces.
* Se logró con este experimento que un paciente pueda el 100% de las veces asociar un problema
con una o varias zona del cuerpo.

#### Esfuerzo total invertido
12 horas / hombres * 2 ingenieros

### Hipotesis de diseño asociadas
#### Punto de sensibilidad
La decisión que nos genera mayor incertidumbre es la relacionada con la usabilidad,
puntualmente la operabilidad que tendrá la aplicación del paciente, debido que, al ser una
aplicación global, se necesita ofrecer al paciente mecanismo que eviten fallas o errores de la
selección de partes del cuerpo, debido a la ambigüedad de nombres, vicios del lenguaje,
nombramiento coloquial, que impidan que el medico pueda dar un diagnóstico correcto.

#### Historia de AX asociada
HA08-REGISTRO CASO POR PARTE DEL PACIENTE
Como Paciente quiero poder registrar mi caso dermatológico en la aplicación DermoSolutions,
para que mi caso este disponible para ser tomado o rechazado por un médico el 100 % de las
veces
#### Nivel de incertidumbre
Medio (En una escala del 1-10, corresponde a un 6)
Existe una incertidumbre media, porque el equipo de desarrollo no conoce completamente el
SDK Flutter y el uso de librerías graficas que nos permitan cumplir la hipótesis de diseño

### Evidencias
* [Video primer avance](https://uniandes.voicethread.com/share/21312286/)
* [Repositorio Github](https://github.com/albcm-uniandes/usability-experiment-dermosolutions)
* Imagenes de demostración 

Vista trasera con 4 partes involucradas
![image](https://user-images.githubusercontent.com/78766013/204176269-e3029950-a34e-4c67-8bf1-c2840f0b3b67.png)
Vista izquierda con 2 partes seleccionadas
![image](https://user-images.githubusercontent.com/78766013/204176323-d937dff1-1796-4353-a35d-0f1db8f2519f.png)
Vista frontal con 2 partes seleccionadas
![image](https://user-images.githubusercontent.com/78766013/204176341-021bb257-728a-4140-9e78-75d0ec5fc1b4.png)
Vista lado derecho con 3 partes seleccionadas 
![image](https://user-images.githubusercontent.com/78766013/204176360-70404aa4-a8d1-439c-934d-4a1e51a5406b.png)


## Analisis de los resultados
* Con este experimento  apreciamos que podemos y haremos uso de un patrón como MVC para separar las representaciones, de la información y de los controladores
* Al usar un estilo como capas o libreria, en donde podremos usar elementos reusables de la interfaz el cual se sirven en forma de capas hacia otro recurso
* Evidencia del uso de la táctica "Aggregate" el cual Permite agrupar objetos de nivel inferior como son las partes del cuerpo en un
solo grupo, de modo que las operaciones se puedan aplicar tanto al grupo como
a sus elementos. Esto liberará al usuario de la carga de escribir la parte del
cuerpo afectada, hacer la misma operación repetidamente, evitar nombres
coloquiales, problemas del lenguaje y errores de escritura.
* Al ver los resultados podemos interpretarlos y ver si los criterios de resultados se cumplieron, en este caso se ve en la evidencia grafica que un usuario desde la interfaz puede seleccionar una o más partes del cuerpo, obteniendo en el controlador de nuestro software el identificador de este, el cual permite evitar la escritura manual de partes del cuerpo que pueden ocasionar ambiguedades, fallas del lenguaje y problemas de internacionalización.
* De los resultados esperados podemos observar que se cumplen las expectativas asi: en conclusión. Se logró  que con el experimento se pueda identificar una zona del cuerpo el 100% de las veces y finalmente se logró con este experimento que un paciente pueda el 100% de las veces asociar un problema
con una o varias zona del cuerpo.



