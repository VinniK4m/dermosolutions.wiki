#### 2.	Hoja de trabajo con objetivos, restricciones y requisitos de calidad. Épicas e historias de usuario en la plataforma escogida (DevOps, Jira, GitHub) 


#### Al menos 2 objetivos  
 
• Se plantea proveer una plataforma tecnológica que le permita a pacientes del área de la dermatología ubicados en cualquier región geográfica, tener acceso a la consulta y diagnóstico, de su tratamiento por parte de un médico especialista dermatológico totalmente en línea. Se espera iniciar operación con 1000 pacientes, y crezca en 10% mensual durante los siguientes 3 años.


 
• Incrementar en un 5% mensual la cobertura de tratamientos dermatológicos en personas que no tienen acceso a un especialista por problemas de ubicación geográfica en los próximos 6 meses. 
 
#### Al menos 2 restricciones de negocio  

• El presupuesto de tecnología para el diseño e implementación de la solución es de 70 millones de pesos

• La arquitectura y diseño de la solución deberá estar terminada en 7 semanas

• Se cuenta con 4 ingenieros de desarrollo trabajando en total 48 horas semanales 
 
#### Al menos 2 restricciones de tecnología  
 

• El paciente solo podrá interactuar con DermoSolutions mediante la aplicación móvil 

• El médico solo podrá interactuar con DermoSolutions mediante la aplicación web
 
• La aplicación debe tener la funcionalidad de diagnósticos automáticos, y de igual manera contar con la funcionalidad de diagnósticos realizados por médicos 

• La aplicación debe estar implementada en los lenguajes Python, nest.js, Angular, Kotlin 
 
####	Al menos 2 requisitos de calidad  
 
• (Desempeño/Latencia) Se espera que una vez el paciente envíe un diagnóstico automático, pueda recibir los resultados en menos de 4 segundos 

• (Desempeño/Escalabilidad) Se espera que el sistema pueda iniciar operación con 1000 pacientes, y crezca en 10% mensual durante los siguientes 3 años 

• (interoperabilidad) (habilidad de dos sistemas de Intercambiar información e interpretar correctamente) El sistema debe poder interactuar con diferentes servicios de Ontologías y modelos analíticos sin cambios en el software, sólo mediante cambios en la configuración (90% de los datos recibidos se deben poder interpretan correctamente, 10% se solicita que me reenvíen la información debido a que no fue posible interpretarla) 

• (Disponibilidad) El sistema debe estar disponible 7x24x365 (degradación del servicio, detección de fallas) los 99.9999%

• (Seguridad) El sistema debe garantizar que todos los datos enviados y almacenados no sean adulterados o modificados (100% de la información debe viajar encriptada y con autorización) 

• (Seguridad) El sistema debe garantizar la confidencialidad de la información de los pacientes y no permitir la divulgación no autorizada de los mismos (100% deben la información solo puede ser modificada por consultada por usuarios autenticados y autorizados en el sistema) 

#### Épicas

|Épica| 
|--------------------|
|Gestionar Pacientes|
|Administrar Datos Médico|
|Gestión de un Caso|
|Reclamación Caso|
|Gestión Médico|
|Módulo Reportes|
|Aceptar Términos|
|Gestión de Consultas|
|Gestión de Perfil de Usuario|
|Gestión de Ontología|



#### Historias de Usuario

|Código	| Nombre	| Descripción	| Responsable                        |
|--------------------|-----------------------------|--------------------|-----------------------------|
| HU001   | Consultar historia clínica del paciente     |Como médico quiero poder consultar la historia clínica de un paciente y esta información esté disponible el 99,999% del tiempo, incluyendo las imágenes de sus problemas dermatológicos, para que cuando desee realizar un diagnóstico pueda ver la información del paciente en el momento que es requerida.  | Médico |
| HU002   | Registro de la historia clínica del paciente     |Como médico quiero poder editar la historia clínica de un paciente y registrar la información de la historia en menos de 5 segundos, para mantener actualizada y disponible la información del paciente en el sistema.  | Médico |
| HU003   | Consulta de la información enviada por el paciente    |Como médico quiero poder visualizar la información enviada por el paciente de su caso dermatológico en menos de 5 segundos después de dar clic en el botón visualizar, para poder decidir entre tomar el caso o simplemente no hacerlo.  | Médico |
| HU004   | Actualizar información personal del médico    |Como Médico quiero poder actualizar mi información personal de forma segura, para que los pacientes puedan visualizar la información realmente cargada por el médico.  | Médico |
| HU005   | Establecer el diagnostico de un caso por parte del médico    |Como Medico quiero poder consultar la descripción de un caso de dermatología de un paciente y realizar mi diagnóstico como médico especialista, la información debe quedar registrada en el sistema en menos de 5 segundos, para que la información esté disponible en el sistema en el menor tiempo posible.  | Médico |
| HU006   | Realizar registro del médico en la aplicación DermoSolutions    |Como médico quiero poder registrarme en la aplicación DermoSolutions, la aplicación debe estar disponible el 99.999% de las veces, para poder iniciar con el proceso de diagnóstico en la aplicación.  | Médico |
| HU007   | Solicita o libera el caso de un paciente    |Como médico quiero poder solicitar o liberar un caso de un paciente en menos de 5 segundos, para permitir a otros médicos tomar el caso.  | Médico |
| HU008   | Consulta reporte Pacientes asignados    |Como Médico quiero poder consultar los pacientes que tengo asignados en menos de 5 segundos, para poder visualizar los pacientes que tengo pendientes de diagnóstico y poder continuar con el propósito de la solución.  | Médico |
| HU009   | Registro y aceptación de términos del paciente en DermoSolutions    |Como paciente quiero poder registrarme en la aplicación DermoSolutions, la aplicación debe estar disponible el 99.999% de las veces, para poder realizar mi registro sin ningún tipo de inconvenientes de disponibilidad del software.  | Paciente |
| HU010   | Permitir consultar a los pacientes, el médico especialista que tiene a cargo su caso    |Como Paciente quiero poder consultar el perfil del médico que tomo mi caso en menos de 5 segundos, para saber que experiencia, estudios y certificación tiene el médico.  | Paciente |
| HU011   | Permitir al paciente crear un perfil de usuario    |Como paciente quiero poder crear mi perfil en la aplicación y registrarla en menos de 5 segundos, para que los médicos puedan ver mi perfil asociado a mi caso dermatológico.  | Paciente|
| HU012   | Permitir al usuario crear un perfil dermatológico    |Como paciente quiero poder crear mi perfil dermatológico en la aplicación y registrarla en menos de 5 segundos, para que los médicos puedan ver mi perfil asociado a mi caso dermatológico.  | Paciente|
| HU013   | El paciente puede solicitar un diagnóstico automático    |Como paciente quiero poder solicitar mi diagnostico automático con un porcentaje del 90% de los datos recibidos se puedan interpretan correctamente, para poder iniciar cuanto antes mi proceso de recuperación.  | Paciente|
| HU014   | Envío de información del paciente a un diagnóstico externo    |Como Paciente quiero poder enviar mi información en el servicio de diagnóstico automático asegurando que el 100% de la información deben viajar encriptada y con autorización, para estar seguro de que mi información no va a ser alternada por personas externas al proceso.  | Paciente|
| HU015   | Aceptación o Rechazo del Diagnostico por parte del paciente    |Como Paciente quiero poder aceptar o rechazar el diagnostico que me fue enviado, para que en caso de ser rechazado el diagnostico el problema se vuelva a poner disponible para otros médicos.  | Paciente|
| HU016   | Envío de inquietudes o reacciones sobre el tratamiento al médico |Como Paciente quiero poder enviar mis inquietudes o reacciones al médico sobre mi tratamiento, para tener claridad sobre dudas o pasos a seguir en mi tratamiento.  | Paciente|
| HU017   | Registro caso por parte del paciente |Como Paciente quiero poder registrar mi caso dermatológico en la aplicación DermoSolutions, para que mi caso este disponible para ser tomado o rechazado por un médico.  | Paciente|
| HU018   | Recordatorio sobre los medicamentos que deben ser aplicados por el paciente. |Como Paciente quiero recibir por parte de la aplicación recordatorios sobre los medicamentos o cremas que deba aplicarse el paciente durante el tratamiento, para poder llevar de manera satisfactoria y en los tiempos apropiados mi tratamiento.  | Paciente|
| HU019   | Visualización de la agenda del médico de los próximos meses. |Como Médico quiero poder visualizar en mi agenda las citas que tengo programadas en los próximos meses, para poder realizar el estudio de los casos y programar de mejor manera el tiempo.  | Médico|
| HU020   | Generación reportes genéricos para el médico. |Como Médico quiero poder generar reportes a partir de filtros de búsqueda, que permita al médico tener información  general de pacientes, ubicación geográfica de pacientes, casos , diagnósticos, tratamientos, para poder realizar un análisis más completo de todos los factores asociados a un caso dermatológico.  | Médico|


#### Backlog de arquitectura 

|Atributo de Calidad      | Estímulo    | Respuesta      | Medida de la Respuesta                     |
|--------------------|-----------------------------|--------------------|-----------------------------|
| Disponibilidad   | Opción consultar historia clínica del paciente     |Visualización de la historia clínica del paciente    | Disponibilidad del sistema 100% |
|Latencia	|Opción grabar historia clínica del paciente |	Correcto registro de la  historia clínica del paciente 	|En menos de 5 segundos por registro|
|Latencia	|Opción visualizar información del caso del paciente 	|Visualización completa de la información enviada por el paciente relacionada a su caso |	En menos de 5 segundos por paciente|
|Seguridad|	Opción registro de información personal del médico. |Visualizar la información registrada por el médico autenticado y autorizado|	 	100% de los usuarios deben estar autenticados y autorizados para registrar información|
|Latencia	|Opción registrar diagnóstico del  paciente| 	Visualización del diagnóstico registrado por el médico en el sistema| 	En menos de 5 segundos por paciente|
|Disponibilidad |Opción registro información del médico|	Correcto registro del médico en la aplicación DermoSolutions.| 	Disponibilidad del sistema 100%|
|Latencia	|Opción solicitar caso de un paciente| 	El sistema debe asociar el caso al médico que los solicitó y eliminar el caso de la lista de casos disponibles|	En menos de 5 segundos por caso|
|Latencia	|Opción de reportes pacientes asignados| 	El sistema debe mostrar la lista de pacientes asignados a un médico seleccionado	|El reporte debe mostrar la información en menos de 5 segundos.|
|Disponibilidad	|Opción registro y aceptación de términos del paciente|	Correcto registro del paciente en la aplicación DermoSolutions.| 	Disponibilidad del sistema en el  momento de realizar el registro 100%|
|Latencia	|Opción consultar mi médico especialista| 	El sistema debe mostrar la información del médico que está atendiendo el caso del paciente.	|La información del médico se debe visualizar en menos de 5 segundos|
|Latencia	|Opción crear perfil de usuario del paciente|	Correcto registro del perfil de usuario del paciente en la aplicación DermoSolutions. |	La información del perfil del paciente se debe registrar en menos de 5 segundos|
|Latencia	|Opción crear perfil  dermatológico del paciente|	Correcto registro del perfil dermatológico del paciente en la aplicación DermoSolutions.| 	La información del paciente se debe registrar en menos de 5 segundos|
|Interoperabilidad	|Opción solicitar diagnostico automático|	Respuesta del diagnóstico automático que permita interpretar correctamente los resultados 	|El 90 % de los datos recibidos se deben poder interpretar correctamente, se admite un 10% de información que no se recibió o no se pudo interpretar correctamente, se debe solicitar nuevamente dicha información|
|Seguridad	|Opción solicitar diagnostico automático|	Respuesta del diagnóstico automático con total confidencialidad	|El 100 % de los datos enviados  deben viajar encriptados y con autorización
|Latencia|	Opción de reportes médicos asignados |	El sistema debe mostrar el médico asignado a un paciente determinado|	El reporte debe mostrar la información en menos de 5 segundos.|
|Latencia|	Opción de reportes médicos asignados |	El sistema debe mostrar el médico asignado a un paciente determinado|	El reporte debe mostrar la información en menos de 5 segundos.|