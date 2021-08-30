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
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Dev | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

![](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo07/blob/main/recursos/gitflow.jpg)
  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

| Acción                  | Quién                          | Cuándo                              | Dónde                   |
|-------------------------|--------------------------------|------------------------------------|-------------------------|
| Hacer `pull` antes de cada `push`| Cualquier miembro del equipo| Posterior a cada desarrollo que esté listo para hacer commit| git terminal |
| Crear mensajes del cada commit concisos | Cualquier miembro del equipo|Posterior a cada desarrollo que esté listo para hacer commit                                      | git terminal |
| Convenir los cambios relacionados con los repositorios| Cualquier miembro del equipo| En las sesiones de trabajo en equipo | A través de video llamadas |
| Hacer el desarrollo con TDD | Cualquier miembro del equipo | Durante el proceso de desarrollo  | Ropositorio local   |
| Luego de cada `push` a la rama de desarrollo de la HU se correran las pruebas unitatias. Si no se identifican errores se hace `merge` en `dev` de los cambios | Proceso automatizado en Github Actions | Luego de cada `push` a HU*  | Ropositorio remoto   |
| Para cada release se crea la rama `release` desde `develop` con los cambios de los features correspondientes. Se ejecutan nuevamente las pruebas unitarias en `release`, si no se generan errores se hace `merge` en `main`. | Reponsable del release ejecuta workflow en Github Actions | Para cada release  | Ropositorio remoto   |