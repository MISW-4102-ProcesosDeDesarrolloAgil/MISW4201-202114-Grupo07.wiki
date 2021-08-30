## GitFlow base

A continuación se propone un flujo de trabajo base para el desarrollo del proyecto del curso.

### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|MISW4201-202114-Grupo07|https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo07|Llevar el registro de los cambios y el historial de revisión de los archivo que realiza cada integrante del equipo de trabajo en el repositorio. |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

![](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo07/blob/main/gitflow.jpg)
  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Column 1                                                                                                        |Column 2       |Column 3                                                  |Column 4              |
|----------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------|----------------------|
|Acción                                                                                                          |Quién          |Cuándo                                                    |Dónde                 |
|Hacer fork del proyecto                                                                                         |Desarrolladores|Al inicio del proyecto                                    |Github                |
|El nombre de los feature branch <Codigo de la HU>-<Nombre de la HU>                                             |Desarrolladores|Al crear un feature branch                                |Repositorio localmente|
|Los pull request deben ser revisados, aprobados y mergeados por otro desarrollador                              |Desarrolladores|Al solicitar merge del feature branch al branch de develop|Github                |
|Al rechazar pull request siempre se debe dejar un comentario de feedback                                        |Desarrolladores|Al revisar un pull request                                |Github                |
|Al subir un pull request las pruebas unitarias deben pasar (Verde)                                              |Desarrolladores|Al subir pull request                                     |Github                |
|Al mergear un release a master, se debe crear un tag de version                                                 |Desarrolladores|Al mergear de release a master                            |Github                |
|Cada pull request debe contener una descripcion general de los cambios realizados y screenshots de ser necesario|Desarrolladores|Al crear un pull request                                  |Github                |
|Cada commit debe estar identificado con la historia de usuario relacionada y el  código color de la prueba      |Desarrolladores|Al solicitar merge del feature branch al branch de develop|Github                |
