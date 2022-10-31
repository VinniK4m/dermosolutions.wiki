# 1. Aplicación bajo pruebas

## 1.1 Nombre aplicación
Dermosolutions

## 1.2 Version
V1.0.0

## 1.3 Descripción
Dermosolutions es un conjunto de aplicaciones orientadas a la telemedicina que buscan facilitar la interacción entre usuarios que desean conocer información fiable de diagnósticos y tratamiento de incidencias dermatológicas de manera supervisada por un profesional de la salud y también por medio del diagnóstico automatizado.

## 1.4 Funcionalidades CORE:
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

## 1.5 Diagrama de arquitectura:
## 1.6 Diagrama de contexto:
## 1.7 Modelo de datos
## 1.8 Modelo de GUI

# 2. Contexto de la estrategia de pruebas

## 2.1 Objetivos
### 2.1.1 Objetivo General
### 2.1.2 Objetivos Especificos

## 2.2 Duración de la iteración de pruebas

## 2.3 Presupuesto de pruebas
### 2.3.1 Recursos humanos
### 2.3.2 Recursos computacionales
#### 2.3.2.1 Equipos de gestión y comunicación
### 2.3.3  Recursos Económicos para la contratación de servicios/personal:


# 2.4 TNT ( Tecnicas, Niveles y tipos ) de pruebas:
# 2.5 Distribución de esfuerzo
