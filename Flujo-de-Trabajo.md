## GitFlow base

El presente es el flujo de trabajo para el desarrollo del proyecto lonic.

### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|Grupo27 |https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo27. |Código de la aplicación. |
|Issues. |https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo27/issues. |Kanban para el desarrollo de la aplicación.|
|Actions. |https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo27/actions. |Scripts de automatización.|
|Wiki. |https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo27/wiki. |Documentación de la aplicación.|
  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente. |
|Release | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|HotFix | Esta rama de mantenimiento o de corrección sirve para reparar rápidamente las publicaciones de producción.|
|Desarrollo | En esta rama se integran los cambios desarrollados en cada feature. |
|Features | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario y se identifica mediante la sigla LONIC-xx.|

### Flujo
---

![](https://github.com/J3LopezL/Imagenes/blob/main/GitFlow.svg)
  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Crear Rama Feature. |Cada integrante del equipo. |Al iniciar el desarrollo de la Historia de Usuario. |Github y estación de trabajo. |
|Desarrollo Historia de Usuario. |Cada integrante del equipo. |Durante el desarrollo del Sprint. |En la estación de trabajo. |
|Sincronizar rama Feauture. |Cada integrante del equipo. |Durante el desarrollo de la Historia de Usuario en Sprint. |Github / Estación de trabajo. |
|Solicitud Pull Requests. |Cada integrante del equipo. |Al terminar el desarrollo de la Historia de Usuario. |GitHub. |
|Crear Script Actions. |Equipo Scrum / Scrum Master. |Antes de integrar ramas Feature al Master. |GitHub Actions. |
|Autorizar Pull requests. |Actions / Scrum Master. |Una vez verificados los requerimientos. |GitHub merge a la rama Master / Main. |
|Generar rama Release. | Actions / Scrum Master. | Al finalizar el Sprint. | Repositorio Github |